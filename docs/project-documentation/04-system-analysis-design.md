# 4. System Analysis & Design

## 4.1 Problem statement & objectives

**Problem.** A company moving to AWS needs more than servers that work. Its network must keep attackers out,
connect the office and other networks without opening a path to everything, filter attacks before they reach
the application, and show within minutes when something goes wrong, with the evidence to prove what happened.

**Goals.** The five objectives O1–O5 and the scope are in [01-project-planning.md §1.1](01-project-planning.md).
The functional and non-functional requirements are in [03-requirements.md](03-requirements.md).

### Use case diagram

```mermaid
flowchart LR
    V([Visitor])
    E([Engineer])
    O([Office employee])
    S([Security analyst])
    A([Auditor])
    subgraph SYS[Secure AWS network]
        UC1[UC-1 Browse website / web app]
        UC2[UC-2 Administer a server]
        UC3[UC-3 Use internal systems from the office]
        UC4[UC-4 Consume a partner service via PrivateLink]
        UC5[UC-5 Detect suspicious activity]
        UC6[UC-6 Investigate an incident]
        UC7[UC-7 Contain a compromised host]
        UC8[UC-8 Change the infrastructure]
        UC9[UC-9 Switch the lab off / on]
    end
    V --- UC1
    E --- UC2
    E --- UC8
    E --- UC9
    E --- UC7
    O --- UC3
    S --- UC5
    S --- UC6
    S --- UC7
    A --- UC6
    UC2 -. hub server .-> UC4
```

The descriptions of each use case (actor, main flow, result) are in [03-requirements.md §3.3](03-requirements.md).

### Architecture

**Style.** A **hub-and-spoke network** with **layered defence in depth**: every request passes several
independent controls (edge, subnet tier, network ACL, security group, DNS filter), and each one can stop an
attacker on its own. The infrastructure is **modular infrastructure as code**: five Terraform modules, one per
workstream, wired together in one environment and switched on in stages.

![Architecture diagram](../architecture/architecture.png)

![Traffic flows](../architecture/traffic-flows.png)

| Layer | Components | Interaction |
|---|---|---|
| Edge | CloudFront (site + app), AWS WAF, Shield Standard | Filters every request before it reaches the VPC; the only public entry point |
| Hub – public tier | Application Load Balancer, NAT gateway | ALB accepts CloudFront's prefix list only and requires a secret origin header |
| Hub – private app tier | Web server (EC2), PrivateLink interface endpoint | Accepts HTTP from the ALB only; outbound through NAT |
| Hub – isolated data tier | RDS MySQL 8.4 | Local route only; NACL admits 3306 from the app subnets only; TLS required |
| Connectivity | VPC peering (Spoke A), Transit Gateway with hub / spokes / on-prem route tables (Spoke B, office), Site-to-Site VPN, PrivateLink, VPC endpoints | Route tables decide who can reach whom |
| Security & monitoring | CloudTrail, Flow Logs, CloudWatch alarms, GuardDuty, AWS Config, Security Hub, DNS Firewall, Session Manager logging, Athena, SNS | Records, detects and alerts across every layer |

Network addressing: [cidr-plan.md](../architecture/cidr-plan.md) · routing: [route-tables.md](../architecture/route-tables.md) ·
design decisions D1–D15 and their trade-offs: [final-report.md §8](../final-report.md).

## 4.2 Database design & data modelling

The project is a network, not an application, so there is **no application data model**. The RDS database
`appdb` exists to prove the data tier is isolated and reachable only from the app tier (tests T2, T5, T42, T43);
it holds no application tables. The data the project does design and store is **security data**: logs and
evidence. That is what this section models.

### Conceptual model (ER diagram of the network and evidence data)

```mermaid
erDiagram
    VPC ||--|{ SUBNET : contains
    SUBNET ||--o{ NETWORK_INTERFACE : hosts
    INSTANCE ||--|{ NETWORK_INTERFACE : "attached to"
    NETWORK_INTERFACE }o--|{ SECURITY_GROUP : "filtered by"
    SUBNET }o--|| NETWORK_ACL : "filtered by"
    NETWORK_INTERFACE ||--o{ FLOW_LOG_RECORD : produces
    INSTANCE ||--o{ GUARDDUTY_FINDING : "subject of"
    INSTANCE ||--o{ EBS_SNAPSHOT : "evidence of"
    IAM_PRINCIPAL ||--o{ CLOUDTRAIL_EVENT : performs
    CLOUDTRAIL_EVENT }o--o| INSTANCE : "acts on"
    INCIDENT ||--|{ EBS_SNAPSHOT : preserves
    INCIDENT ||--|{ GUARDDUTY_FINDING : "triggered by"
    INCIDENT ||--|{ CLOUDTRAIL_EVENT : "audited by"

    FLOW_LOG_RECORD {
        string interface_id FK
        string srcaddr
        string dstaddr
        int dstport
        string action
        bigint start
    }
    EBS_SNAPSHOT {
        string snapshot_id PK
        string volume_id
        string tag_Case
        string tag_Phase
    }
    INCIDENT {
        string case_id PK "IR-001"
        string status
    }
```

### Logical & physical schema

**Athena table `vpc_flow_logs`** (created by saved query 01, `terraform/modules/monitoring/athena.tf`), an
external table over the default VPC Flow Logs format in S3:

| Column | Type | Meaning |
|---|---|---|
| `version` | int | flow-log format version (2) |
| `account_id` | string | AWS account |
| `interface_id` | string | network interface that saw the traffic – the key that links a record to an instance |
| `srcaddr`, `dstaddr` | string | source and destination IP |
| `srcport`, `dstport` | int | ports |
| `protocol` | bigint | IANA protocol number (6 TCP, 17 UDP, 1 ICMP) |
| `packets`, `bytes` | bigint | volume |
| `start`, `end` | bigint | aggregation window (Unix seconds) |
| `action` | string | `ACCEPT` or `REJECT` |
| `log_status` | string | `OK`, `NODATA`, `SKIPDATA` |

Physical storage: `s3://secnet-logs-<account>/flowlogs/<vpc-name>/AWSLogs/...`, space-separated text,
10-minute aggregation, encrypted (SSE-S3), versioned, lifecycle-expired.

**Normalisation.** Flow-log, CloudTrail and finding records are append-only event logs, intentionally kept
denormalised (one self-contained row per event) so they can be queried directly and never updated. In
production we would add partitioning by date (partition projection) to reduce the data Athena scans.

**Other data stores**

| Store | Contents | Protection |
|---|---|---|
| S3 logs bucket | CloudTrail, VPC Flow Logs, Athena results | Private, encrypted, versioned, TLS-only policy |
| CloudWatch Logs | 1-minute flow-log copy for alarms, WAF logs, Session Manager sessions | Retention 14–30 days |
| RDS MySQL `appdb` | No application tables (connectivity proof) | Private isolated subnets, encrypted, TLS required, password in Secrets Manager |
| Terraform state (S3) | Resource IDs and attributes, some sensitive values | Private, encrypted, versioned bucket with state locking |
| EBS snapshots | IR evidence (`Case=IR-001`, `Phase=pre-containment`) | Kept outside Terraform so teardown cannot delete evidence |

## 4.3 Data flow & system behaviour

### DFD – context level (level 0)

```mermaid
flowchart LR
    V[Visitor] -- HTTPS requests --> SYS((Secure AWS network))
    SYS -- web pages --> V
    O[Office network] -- IPsec traffic --> SYS
    E[Engineer] -- Terraform changes, SSM sessions --> SYS
    SYS -- alerts by email --> S[Security analyst]
    S -- queries, containment approval --> SYS
    SYS -- logs, CloudTrail events --> A[Auditor]
```

### DFD – level 1

```mermaid
flowchart TB
    V[Visitor] -->|request| P1[1 Edge filtering<br/>CloudFront + WAF]
    P1 -->|blocked request| L1[(WAF logs)]
    P1 -->|allowed, site| D1[(S3 site bucket)]
    P1 -->|allowed, app + secret header| P2[2 Load balancing<br/>ALB]
    P2 --> P3[3 Web server]
    P3 -->|SQL over TLS| D2[(RDS MySQL)]
    O[Office] -->|IPsec| P4[4 Hybrid routing<br/>VPN + TGW]
    P4 --> P3
    P3 -->|DNS query| P5[5 DNS filtering<br/>DNS Firewall]
    P5 -->|DNS logs| P6
    P3 & P4 -->|flow records| D3[(S3 logs bucket)]
    D3 --> P6[6 Detection<br/>alarms, GuardDuty]
    P6 -->|email| S[Security analyst]
    S -->|queries| P7[7 Investigation<br/>Athena]
    D3 --> P7
    E[Engineer] -->|API calls| P8[8 Change & audit<br/>Terraform, CloudTrail]
    P8 -->|events| D3
```

### Sequence diagram – a visitor uses the web app

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant CF as CloudFront
    participant W as AWS WAF
    participant ALB as Load balancer
    participant EC2 as Web server
    participant DB as RDS MySQL
    B->>CF: HTTPS GET /
    CF->>W: inspect request
    alt SQL injection, XSS, flood or blocked country
        W-->>B: 403 Forbidden (logged, may alarm)
    else allowed
        CF->>ALB: HTTP + X-Origin-Verify header (from CloudFront prefix list)
        alt header missing or wrong
            ALB-->>CF: 403 (fixed response)
        else header valid
            ALB->>EC2: forward to target group
            EC2->>DB: MySQL over TLS (3306, app subnets only)
            DB-->>EC2: result
            EC2-->>ALB: page
            ALB-->>CF: 200
            CF-->>B: 200 + security headers
        end
    end
```

### Sequence diagram – incident detection and containment (IR-001)

```mermaid
sequenceDiagram
    autonumber
    participant V as Compromised host
    participant SA as Spoke A
    participant FL as Flow Logs / DNS logs
    participant CW as CloudWatch + GuardDuty
    participant SNS as SNS email
    participant An as Security analyst
    participant TF as Terraform
    participant CT as CloudTrail
    V->>SA: port scan + SSH attempts
    SA-->>V: REJECT (security group)
    V->>FL: lookup of a C&C / blocklisted domain
    FL->>CW: flow records, DNS queries
    CW->>SNS: alarms (≈ 1 min), GuardDuty finding sev 8 (≈ 3 min)
    SNS->>An: email
    An->>FL: Athena query 15 (victim lateral movement)
    An->>V: EBS snapshot (Case=IR-001, Phase=pre-containment)
    An->>TF: isolate_victim = true, plan (0 add / 2 change / 0 destroy), approve, apply
    TF->>V: quarantine SG + NACL deny in/out for the host /32
    TF->>CT: CreateTags, ModifyNetworkInterfaceAttribute, CreateNetworkAclEntry ×2
    An->>CT: verify every action is recorded
```

### Activity diagram – change control for every apply

```mermaid
flowchart TD
    A([Change needed]) --> B[Edit Terraform code]
    B --> C[make check: fmt + validate]
    C --> D[Push → CI: fmt, validate, TFLint, Checkov]
    D --> E{CI green?}
    E -- no --> B
    E -- yes --> F[terraform plan -out tf.plan]
    F --> G{Every destroy / replace expected?}
    G -- no --> H[Discard plan, investigate drift] --> B
    G -- yes --> I[Add row to change-log.md]
    I --> J{Approved?}
    J -- no --> B
    J -- yes --> K[terraform apply tf.plan]
    K --> L[Run the matching tests]
    L --> M[Fill in the result in the change log]
    M --> N([Done])
```

### State diagram – a server through an incident

```mermaid
stateDiagram-v2
    [*] --> Normal: terraform apply
    Normal --> Suspicious: alarm or GuardDuty finding
    Suspicious --> Normal: ruled out (own test traffic)
    Suspicious --> EvidencePreserved: EBS snapshot tagged pre-containment
    EvidencePreserved --> Contained: isolate_victim = true (quarantine SG + NACL deny)
    Contained --> Rebuilt: terraform apply -replace
    Rebuilt --> Normal: tests pass
    Contained --> Terminated: infected instance removed
    Terminated --> [*]
```

### State diagram – the environment

Asleep keeps only the baseline (hub VPC, logs, detection, budget); waking creates about 160 resources in one reviewed plan; `make destroy` is for the day after the final presentation.

```mermaid
stateDiagram-v2
    [*] --> Asleep: baseline only
    Asleep --> Awake: plan + apply
    Awake --> Awake: change
    Awake --> Asleep: make sleep
    Awake --> Destroyed: make destroy
    Asleep --> Destroyed: make destroy
    Destroyed --> [*]
```

### Class diagram – Terraform modules

Terraform has no classes; the equivalent structure is **modules** with inputs (variables) and outputs. The
environment `envs/dev` composes them.

```mermaid
classDiagram
    class EnvDev {
        +enable_compute
        +enable_nat
        +enable_hybrid
        +enable_vpn
        +enable_edge
        +enable_detection
        +enable_ir
        +isolate_victim
    }
    class vpc {
        +vpc_cidr
        +public/private/data/tgw_subnet_cidrs
        +quarantine_cidrs
        -> vpc_id, subnet_ids, route_table_ids
    }
    class compute {
        +vpc_id, subnet_ids
        +cloudfront_only
        +origin_verify_secret
        -> alb_dns_name, web_instance_id, db_endpoint
    }
    class connectivity {
        +hub_vpc_id, spokes, onprem_cidr
        +enable_vpn
        -> tgw_id, spoke_vpc_ids, vpn_connection_id
    }
    class edge {
        +alb_dns_name, enable_app
        +rate_limit, blocked_countries
        -> cloudfront_domain, app_domain, web_acl_arn
    }
    class monitoring {
        +vpc_ids, alert_email
        +reject_alarm_threshold
        -> logs_bucket_name, trail_arn, network_alerts_topic_arn
    }
    EnvDev *-- vpc
    EnvDev *-- compute
    EnvDev *-- connectivity
    EnvDev *-- edge
    EnvDev *-- monitoring
    compute ..> vpc : subnets
    connectivity ..> vpc : hub VPC, TGW subnets
    edge ..> compute : ALB DNS name
    monitoring ..> vpc : VPC IDs
    monitoring ..> connectivity : spoke VPC IDs
```

Features outside the modules are one file each in `envs/dev`: `security_layers.tf` (D10–D14), `dns.tf`,
`endpoints.tf`, `privatelink.tf`, `victim.tf` + `isolation.tf` (IR), `waf_monitoring.tf`, `budget.tf`,
`site_content.tf`, and the design-only `client_vpn.tf` and `mirroring.tf`.

## 4.4 UI/UX design & prototyping

The project has two user-facing surfaces: the **project website** (served by the edge it describes) and the
**test runner output** shown during the demo. There is no application UI.

### Website wireframe

```
┌──────────────────────────────────────────────────────────┐
│ DEPI graduation project · Group · track                  │
│ Secure AWS Network Architecture & Hybrid Connectivity    │
│ lead paragraph                                           │
│ ● "You are reading this page through CloudFront + WAF"   │
├──────────────────────────────────────────────────────────┤
│ sticky nav: At a glance · Why · This page · Architecture │
│             · What it does · Security layers · Proof ·   │
│             How we work · Production next steps          │
├──────────────────────────────────────────────────────────┤
│ At a glance: project roadmap image                       │
│ Why: 4 cards                                             │
│ How this page reaches you: browser → CloudFront → WAF →  │
│                            private S3                    │
│ Architecture + traffic-flow diagrams (click for full)    │
│ Features · layers · proof stats + table · next steps     │
├──────────────────────────────────────────────────────────┤
│ footer                                                   │
└──────────────────────────────────────────────────────────┘
```

### UI/UX guidelines

| Aspect | Choice |
|---|---|
| Layout | Single page, 1080 px reading width, sticky section navigation, cards and tables |
| Colour | Neutral background and text; accent purple; semantic colours aligned with the diagrams: orange = edge, blue = network, red = detection, green = OK |
| Theme | Light and dark (follows the visitor's system setting via `prefers-color-scheme`) |
| Typography | System font stack (`system-ui`, Segoe UI, Roboto), 16 px body, fluid heading size |
| Accessibility | Descriptive `alt` text on every diagram; colour tokens defined for both themes; labels always in text, not colour alone; fluid heading sizes and a horizontally scrollable table wrapper for narrow screens |
| Performance | One HTML file, three images loaded lazily, served from CloudFront's cache |
| Demo output | Each test prints *Proves*, *Runs on*, *Command*, *Expected* and *Result*, so a non-technical viewer can follow it; a blocked request is marked as the desired result |

## 4.5 System deployment & integration

### Technology stack

| Layer | Technologies |
|---|---|
| Infrastructure as code | Terraform (AWS provider, `random`), S3 backend with native locking |
| Network | Amazon VPC, Transit Gateway, VPC peering, Site-to-Site VPN (strongSwan on EC2 as the office router), PrivateLink, VPC endpoints, Route 53 private zone |
| Edge | CloudFront (Origin Access Control), AWS WAF, Shield Standard, S3 |
| Compute & data ("backend") | Application Load Balancer, EC2 (Amazon Linux, IMDSv2), RDS MySQL 8.4 |
| Security & monitoring | CloudTrail, VPC Flow Logs, CloudWatch, SNS, GuardDuty, AWS Config, Security Hub, IAM Access Analyzer, Route 53 Resolver DNS Firewall, Systems Manager, Athena, Secrets Manager, Parameter Store |
| Frontend | Static HTML/CSS project website |
| Automation & CI | Bash (`scripts/`), Make, GitHub Actions (fmt, validate, TFLint, Checkov), Python (diagrams as code) |

### Deployment diagram

```mermaid
flowchart TB
    subgraph Internet
        U[Visitors]
    end
    subgraph Global[AWS global edge]
        CF[CloudFront site + app]
        WAF[AWS WAF – us-east-1 scope]
    end
    subgraph R[eu-west-1]
        subgraph HUB[Hub VPC 10.0.0.0/16 – 2 AZs]
            PUB[Public subnets: ALB, NAT]
            APP[Private app subnets: web EC2, victim EC2, PrivateLink endpoint]
            DATA[Isolated data subnets: RDS MySQL]
            TGWS[TGW attachment subnets /28]
        end
        SA[Spoke A 10.1.0.0/16: test EC2, SSM endpoints]
        SB[Spoke B 10.2.0.0/16: test EC2, NLB service, SSM endpoints]
        TGW[Transit Gateway: hub / spokes / on-prem route tables]
        OFF[Office VPC 192.168.0.0/16: strongSwan router]
        S3[(S3: site bucket, logs bucket)]
        SEC[CloudTrail · GuardDuty · Config · Security Hub · CloudWatch · SNS · Athena]
    end
    U --> CF --> WAF
    CF --> S3
    CF --> PUB --> APP --> DATA
    HUB <-- peering --> SA
    TGWS --- TGW --- SB
    OFF <-- IPsec VPN --> TGW
    HUB -. logs .-> S3
    S3 -.-> SEC
```

### Component diagram

```mermaid
flowchart TB
    subgraph Repo[Git repository]
        TF[terraform/envs/dev]
        M1[modules/vpc]
        M2[modules/compute]
        M3[modules/connectivity]
        M4[modules/edge]
        M5[modules/monitoring]
        SC[scripts: demo-tests, ir-simulate, vpn-office-setup, sleep]
        MK[Makefile]
        WEB[website/]
        CI[.github/workflows/ci.yml]
    end
    TF --> M1 & M2 & M3 & M4 & M5
    M2 --> M1
    M3 --> M1
    M4 --> M2
    M5 --> M1
    MK --> TF
    MK --> SC
    SC -->|reads outputs| TF
    TF -->|uploads| WEB
    CI -->|checks| TF
    TF -->|state| ST[(S3 state bucket)]
    TF -->|API| AWS[(AWS account)]
```

## 4.6 Additional deliverables

| Item | Answer for this project |
|---|---|
| API documentation | The project exposes no API of its own. Its operating interface is the `Makefile` and the Terraform switches; both are documented in [05-implementation.md §5.3](05-implementation.md) and in `make help`. |
| Testing & validation | 51 test IDs (T1–T51): automated end-to-end tests, manual drills and the IR-001 scenario. Unit-level checks are `terraform validate` and TFLint in CI. See [06-testing-qa.md](06-testing-qa.md). |
| Deployment strategy | One environment (`envs/dev`) in one Region, built in stages by feature switches; changes through plan → review → approve → apply; cost control by `make sleep`. Scaling considerations are the production next steps in [02-literature-review.md §2.2](02-literature-review.md). |
