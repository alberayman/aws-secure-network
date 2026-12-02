# 1. Project Planning & Management

## 1.1 Project proposal

**Overview.** A company is moving its workloads to AWS and connecting its office to the cloud. We design and
build the company's AWS network so that every connection is deliberate, every layer can stop an attacker on
its own, and every action is recorded. Everything is built with Terraform in `eu-west-1` (Ireland) and can be
switched off and rebuilt from code.

**Objectives**

| # | Objective | Measured by |
|---|---|---|
| O1 | Keep attackers out: nothing important has a public IP; each tier accepts traffic only from the tier in front of it | Tests T1–T9, T1b, T42 |
| O2 | Connect other networks safely: hybrid (office VPN) and multi-VPC connectivity with segmentation | Tests T14–T21b, T43 |
| O3 | Filter attacks at the edge, and make the edge impossible to bypass | Tests T27–T34 |
| O4 | Detect, investigate and contain an incident within minutes, without taking the service down | IR-001 (T35–T40), T44–T51 |
| O5 | Run it as a team with change control, CI and cost control | Change log, CI runs, budget (T12, T13) |

**Scope**

| In scope (built and tested) | Design only (documented, not deployed) | Out of scope |
|---|---|---|
| Hub VPC, 3 tiers in 2 AZs; ALB, EC2, RDS MySQL | Client VPN for remote employees (code behind a switch) | Application development (the web page is a test page) |
| VPC peering, Transit Gateway with 3 route tables, Site-to-Site VPN to a simulated office, PrivateLink, VPC endpoints | AWS Direct Connect | Multi-account organisation (AWS Organizations, Control Tower) |
| CloudFront + WAF for the website and the app; Route 53 private zone + health check | Traffic Mirroring (code behind a switch) | High availability for every component (one NAT, single-AZ RDS – cost) |
| CloudTrail, Flow Logs, CloudWatch, GuardDuty, Config, Security Hub, DNS Firewall, Session Manager logging, Athena | | AWS Network Firewall, Shield Advanced |
| Incident response runbook and a full drill (IR-001) | | |

## 1.2 Project plan

### Timeline (actual dates)

The project ran in four technical stages ("weeks" in the DEPI booklet). Each stage was first built by hand in
the console to learn it, deleted, then built in Terraform and tested. The chart shows the dates the work
actually happened, taken from the commit history and the [change log](../change-log.md).

```mermaid
gantt
    title Secure AWS Network – actual timeline (2026)
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    todayMarker off
    section Foundations
    Repo, CI, guides, team split          :done, f1, 2026-10-02, 2d
    AWS account safety, state bucket, budget :done, f2, 2026-10-04, 1d
    section Stage 1 – VPC core
    Console lab + first Terraform build   :done, w1a, 2026-10-05, 1d
    Console lab 1.2/1.3, rebuild, tests, drift drill :done, w1b, 2026-10-11, 1d
    section Stage 2 – Connectivity
    Console lab – peering, TGW, endpoints, PrivateLink :done, w2a, 2026-10-18, 1d
    Terraform – TGW subnets, PrivateLink, NACL drill :done, w2b, 2026-11-17, 1d
    VPN + TGW segmentation, fixes          :done, w2c, 2026-11-21, 1d
    section Stage 3 – Edge
    CloudFront + WAF + D8, geo-block drill :done, w3, 2026-11-21, 1d
    section Stage 4 – Detection & IR
    Security layers D9–D15, Config finding :done, w4a, 2026-11-21, 1d
    IR-001 drill – detect, contain, recover :done, w4b, 2026-11-21, 1d
    section Delivery
    Report, deck, demo runner, dress rehearsal 1 :done, d1, 2026-11-22, 1d
    Cold-start rehearsal 2, roadmap, documentation :done, d2, 2026-12-02, 1d
    Final presentation                     :milestone, m1, 2026-12-04, 0d
```

There were no build sessions between 18 October and 17 November; the plan was re-made on 17 and 21 November
([plan-to-final.md](../plan-to-final.md)). As a result, Client VPN and Traffic Mirroring became design-only.

### Milestones

| Milestone | Date | Evidence |
|---|---|---|
| Repository, CI and team split ready | 2026-10-02 | commit history, [team-roles.md](../team-roles.md) |
| Terraform state backend and account guardrails | 2026-10-04 | change log rows 2026-10-04 |
| Stage 1 built in Terraform and tested | 2026-10-11 | [week1/README.md](../week1/README.md) |
| Stage 2 built in Terraform (TGW, PrivateLink) | 2026-11-17 | [week2/README.md](../week2/README.md) |
| Site-to-Site VPN with TGW segmentation | 2026-11-21 | T17, T18 |
| Stage 3 edge (CloudFront-only ALB, WAF) | 2026-11-21 | [week3/README.md](../week3/README.md) |
| Stage 4 detection layers and IR-001 drill | 2026-11-21 | [week4/README.md](../week4/README.md), [IR-001 timeline](../incidents/IR-001-timeline.md) |
| Full regression 35/35, dress rehearsal 1 | 2026-11-22 | `demo-run-20261122-*.log` |
| Cold-start rehearsal 2 (35/35, IR-001 contained) | 2026-12-02 | `demo-run-20261202-*.log`, change log |
| Final presentation | 2026-12-04 | – |

### Deliverables

The DEPI booklet lists 21 deliverables across the four stages (VPC design, CIDR plan, SG/NACL rules, VPN
configuration, WAF rule set, DDoS plan, flow-log queries, IR runbook, final report, and more). Each one is
mapped to its evidence file and write-up in [evidence/CHECKLIST.md](../evidence/CHECKLIST.md).

### Resource allocation

| Resource | Allocation |
|---|---|
| People | Six students, each leading one workstream and backing up another (section 1.3) |
| AWS | One shared lab account, Region `eu-west-1` (WAF for CloudFront in `us-east-1`); a project IAM user with MFA |
| Budget | Monthly AWS budget of 50 USD with email alerts at 25 %, 50 %, 80 % actual and 100 % forecast; credits excluded so the alerts show real usage |
| Running cost | ≈ 0.50 USD/hour with everything on, ≈ 0.02–0.05 USD/hour asleep (estimates from AWS list prices); the stack is only on during work sessions |
| Tools | Terraform ≥ 1.10, AWS CLI v2, Session Manager plugin, Git + GitHub, GitHub Actions, VS Code |
| Time | Working sessions of 2–3 hours; every session ends with `make sleep` (verified teardown of the expensive parts) |

## 1.3 Task assignment & roles

We are six students working as equals. Each member leads one workstream and backs up another; decisions are
made together. The full table with owned files and booklet deliverables is in [team-roles.md](../team-roles.md).

| # | Name | GitHub | Leads workstream | Main code | Backs up |
|---|---|---|---|---|---|
| 1 | Taghride Ahmed Gadelrab Abdelhafez | @TaghrideAhmed | Networking | `modules/vpc`, `dns.tf` | 2 |
| 2 | Ahlam Reda Abdelmonim Ahmed | @ahlam-reda | Servers and database | `modules/compute`, `victim.tf` | 1 |
| 3 | Mohamed AbdElMeged Hagag | @m7ag2g | Hybrid connectivity | `modules/connectivity` | 4 |
| 4 | Asmaa Salah Elsayed Abbas | @asmaa588 | Edge and access security | `modules/edge`, security groups, endpoints, PrivateLink | 3 |
| 5 | Ahmed Abd El Haleem El Araby | @AhmedelAraby0 | Logging and incident response | `modules/monitoring` | 6 |
| 6 | Alber Ayman Mokhtar Fouad | @alberayman | Repo, CI and reporting | repo, `.github/`, budget, `Makefile` | 5 |

## 1.4 Risk assessment & mitigation plan

| # | Risk | Likelihood | Impact | Mitigation | Status |
|---|---|---|---|---|---|
| R1 | Credentials leak (access key, VPN key) through the repo or screenshots | Medium | High | MFA on all users; `.gitignore` for tfvars, state, plans, VPN configs; VPN key in Parameter Store, never typed; blur rules for evidence | Controlled |
| R2 | Cost overrun from resources left running | Medium | Medium | Expensive parts behind switches; `make sleep` at the end of every session; budget alerts with credits excluded | Controlled |
| R3 | Hidden manual changes make the code and AWS disagree | Medium | Medium | Change log for every apply; `terraform plan` must show "No changes" (T11); drift drill T6 | Controlled |
| R4 | Two people applying at once corrupt the state | Low | High | S3 backend with native state locking; one apply at a time | Controlled |
| R5 | AWS limits block the build (VPC quota, ELB creation) | Medium | Medium | VPC quota raised 5 → 10 (approved); ELB block seen 18 Oct, rehearsals leave time for a support case | Controlled |
| R6 | Lost sessions delay the schedule | Happened | Medium | Re-plan with a cut list: Client VPN and Traffic Mirroring moved to design-only | Accepted |
| R7 | Long build on demo day (RDS ≈ 8 min, CloudFront 5–15 min) | High | Medium | Build at least 1 hour before; timed cold-start rehearsals (22 Nov, 2 Dec) | Controlled |
| R8 | A live demo step fails (VPN, GuardDuty delay, network) | Medium | Medium | Fallback evidence per step in [demo-script.md](../demo-script.md); GuardDuty console if the email is late | Controlled |
| R9 | Sensitive values in Terraform state (DB secret ARN, origin header) | Medium | Medium | State in a private, encrypted, versioned bucket; DB password generated by AWS in Secrets Manager, not in code | Accepted (lab) |
| R10 | Security findings in our own code | Medium | Medium | Checkov scan in CI on every push (soft-fail); 84 findings to triage before it can become a hard gate | **Open** |

## 1.5 KPIs (key performance indicators)

| KPI | Target | Measured | Source |
|---|---|---|---|
| Automated test pass rate (full regression) | 100 % | **35/35** on 2026-11-22 and twice on 2026-12-02 (T39 skipped in the full run by design, passed on its own) | `demo-run-*.log` |
| Live environment matches the code | `terraform plan` = No changes after every apply | Met (T11) | test plan |
| Time to detect – CloudWatch alarms | ≤ 5 min | < 1–2 min after the attack (2026-12-02); ≈ 1 min (2026-11-21) | alarm emails, IR timeline |
| Time to detect – GuardDuty | ≤ 15 min | ≈ 3 min (2026-12-02), ≈ 2.5–3 min (earlier drills) | GuardDuty email |
| Containment without downtime | Website returns 200 while the host is isolated | Met (T39, 2026-11-21, 11-22, 12-02) | T39 |
| Containment is fully audited | Every action found in CloudTrail | 4 events within 4 s (2026-12-02 14:38:35–39) | CloudTrail |
| Rebuild from zero | < 30 min to a working, tested stack | Plan 13:40 → first full test run 14:06 (≈ 26 min including VPN setup), 2026-12-02 | change log, logs |
| Code quality gate | Every push checked; failures fixed before merge | CI on every push; 2 failures caught and fixed (runs #19, #20); #21–#25 green | GitHub Actions |
| Static security scan | 0 untriaged findings | **Not met:** 84 Checkov findings open (most are false positives or accepted lab trade-offs) | CI security-scan |
| Cost while running / asleep | ≤ 50 USD/month budget | ≈ 0.50 USD/h on, ≈ 0.02–0.05 USD/h asleep (estimates); actual figures from Cost Explorer on clean-up day | [final-report.md §9](../final-report.md) |
| Live demo length | ≤ 30 min | 45 min in the 2026-12-02 rehearsal, including waiting for review between steps; solo timing still to confirm | rehearsal notes |
