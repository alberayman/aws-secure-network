# 3. Requirements Gathering

The requirements come from the DEPI Project 2 booklet (21 deliverables over four stages, listed in
[evidence/CHECKLIST.md](../evidence/CHECKLIST.md)) and from the scenario of a company moving its workloads to
AWS. Every functional requirement is linked to the test that proves it ([demo-test-plan.md](../demo-test-plan.md)).

## 3.1 Stakeholder analysis

| Stakeholder | Role in the scenario | Needs | Influence |
|---|---|---|---|
| Company management | Owns the business risk and the budget | Secure service, predictable cost, evidence for auditors | High |
| Security team / SOC analyst | Detects and responds to incidents | Alerts within minutes, logs to investigate, a runbook, containment without downtime | High |
| Cloud / network engineers | Build and operate the network | Infrastructure as code, repeatable builds, change control, no SSH keys to manage | High |
| Office employees | Use internal systems from the office | Private, encrypted access to the hub; nothing more than they need | Medium |
| Customers / website visitors | Use the public website and web app | Fast, available HTTPS site; protection from attacks | Medium |
| Auditors / compliance | Check that controls exist and work | Who did what and when (CloudTrail), configuration rules, test evidence | Medium |
| DEPI instructors and examiners | Assess the project | Working demo, documentation, each member's contribution | High |

## 3.2 User stories

| ID | As a … | I want … | So that … | Accepted when (test) |
|---|---|---|---|---|
| US-01 | visitor | to open the company website over HTTPS | I can read it safely | T28: 200 through CloudFront |
| US-02 | visitor | attacks against the site to be blocked | the site stays safe for me | T29, T30, T31: SQLi/XSS 403, flood rate-limited |
| US-03 | security analyst | the load balancer to accept traffic only from our CloudFront | nobody bypasses the WAF | T1b: direct ALB request gets no answer |
| US-04 | engineer | to get a shell on a server without SSH, keys or open ports | there is nothing to steal or scan | T4: Session Manager shell, no port 22 |
| US-05 | engineer | the database reachable only from the app tier | a breach of anything else cannot reach the data | T2, T5, T42, T43 |
| US-06 | office employee | to reach the hub over an encrypted link | I can use internal systems from the office | T17: IPsec tunnel UP, ping OK |
| US-07 | security analyst | the office to have no route to Spoke B | one connection cannot be used to reach everything | T18: office → Spoke B fails |
| US-08 | engineer | another VPC to publish one service on one port without routing | we share only what is needed | T21: PrivateLink port 80 open, port 22 closed |
| US-09 | security analyst | an email within minutes when a host scans or tries SSH | I can respond quickly | T36: alarm emails |
| US-10 | security analyst | to see who talked to whom, on which port, when | I can investigate with evidence | T37: Athena queries |
| US-11 | security analyst | to preserve the disk before I touch the server | evidence is not destroyed | T38: tagged snapshot |
| US-12 | security analyst | to isolate a compromised server while the website stays up | the incident does not become an outage | T39 |
| US-13 | auditor | every response action recorded with who and when | the response itself is accountable | T40: CloudTrail events |
| US-14 | engineer | servers prevented from resolving malware and botnet domains | infected hosts cannot reach their controllers | T45: DNS Firewall blocks |
| US-15 | manager | the environment switched off when not used and alerts on spend | the lab stays within budget | T13, T41, `make sleep` |

## 3.3 Use cases

| ID | Use case | Primary actor | Main flow | Result |
|---|---|---|---|---|
| UC-1 | Browse website / web app | Visitor | Browser → CloudFront → WAF → S3 (site) or ALB → web server (app) | Page over HTTPS; attacks blocked at the edge |
| UC-2 | Administer a server | Engineer | `aws ssm start-session` → endpoint → instance; session logged to CloudWatch | Shell without SSH; every command recorded |
| UC-3 | Use internal systems from the office | Office employee | Office router → IPsec VPN → Transit Gateway → hub | Access to the hub only |
| UC-4 | Consume a partner service | Hub server | Interface endpoint → PrivateLink → NLB in Spoke B | One service, one port, no routing |
| UC-5 | Detect suspicious activity | (system) → Security analyst | Flow logs / DNS / CloudTrail → CloudWatch alarms and GuardDuty → SNS email | Analyst alerted in minutes |
| UC-6 | Investigate an incident | Security analyst | Athena saved queries over flow logs; CloudTrail event history | Timeline of what happened |
| UC-7 | Contain a compromised host | Security analyst + engineer | Snapshot → `isolate_victim = true` → plan → approve → apply | Host isolated, site up, actions audited |
| UC-8 | Change the infrastructure | Engineer | Edit code → CI checks → plan → review → change-log row → approve → apply | Controlled, logged change |
| UC-9 | Switch the lab off / on | Engineer | `make sleep` / plan + apply | Cost down / environment back, identical |

## 3.4 Functional requirements

| ID | Requirement | Booklet deliverable | Verified by |
|---|---|---|---|
| FR-01 | Hub VPC with public, private-app and isolated-data subnets across two Availability Zones | 1, 2 | T3, T42 |
| FR-02 | Internet-facing load balancer, web server in private subnets, private encrypted MySQL database | 3 | T1, T2, T5 |
| FR-03 | Security groups chained by group reference; NACLs as a second, stateless layer; default SG closed | 4 | T6–T9, T46 |
| FR-04 | Administrative access without SSH (Session Manager), sessions logged | + (bastion vs SSM) | T4, T48, T51 |
| FR-05 | Spoke VPCs connected by VPC peering and by Transit Gateway, with segmentation by route table | 7, 8, 10 | T14–T16, T18 |
| FR-06 | Site-to-Site IPsec VPN from a simulated office to the Transit Gateway | 9, 11 | T17 |
| FR-07 | Private hosts managed and served without internet access (VPC endpoints, PrivateLink) | 8 | T19–T21 |
| FR-08 | Static website in a private S3 bucket served only through CloudFront | 12 | T27, T28 |
| FR-09 | AWS WAF with managed rules, rate limiting and geo-blocking in front of the site and the app | 13 | T29–T32, T29b |
| FR-10 | Load balancer reachable only from our CloudFront distribution | 15 | T1b |
| FR-11 | Private DNS names and an end-to-end health check of the public path | 16 | T34 |
| FR-12 | DDoS mitigation plan per layer | 14 | [final-report.md §5](../final-report.md) |
| FR-13 | CloudTrail, VPC Flow Logs (all VPCs), CloudWatch alarms and SNS email alerts | + , 18 | T10, T26, T33, T36 |
| FR-14 | Flow-log investigation queries (Athena) | 17 | T37 |
| FR-15 | Threat detection and posture: GuardDuty, AWS Config rules, Security Hub, IAM Access Analyzer | – (D10–D13) | T44, T46, T47, T50 |
| FR-16 | DNS egress filtering (DNS Firewall: own blocklist + AWS managed malware/botnet lists) | – (D12) | T45 |
| FR-17 | Encryption in transit enforced for S3 and MySQL | – (D15) | T49 |
| FR-18 | Incident response runbook with evidence preservation, containment, audit and recovery | 19, 20 | T35–T40 |
| FR-19 | Final secure network report | 21 | [final-report.md](../final-report.md) |
| FR-20 | Remote-employee VPN (Client VPN) and Direct Connect design | + | Design only ([final-report.md §7](../final-report.md)) |

## 3.5 Non-functional requirements

| ID | Category | Requirement | How it is met / measured |
|---|---|---|---|
| NFR-01 | Security | No server or database has a public IP; only the ALB faces CloudFront | T1b, T2, T3 |
| NFR-02 | Security | Least privilege between tiers and networks; blocked paths are tested, not assumed | 9 blocked paths in the traffic-flow diagram; T16, T18, T43 |
| NFR-03 | Security | No secrets in code, state outputs shown on screen, or screenshots | Secrets Manager, Parameter Store SecureString, `.gitignore`, blur rules |
| NFR-04 | Performance (detection) | Alerts within 5 minutes (alarms), 15 minutes (GuardDuty) | Measured < 1–2 min and ≈ 3 min (KPIs, section 1.5) |
| NFR-05 | Performance (response) | Containment applied within minutes of approval, without downtime | T39; CloudTrail shows all actions within seconds |
| NFR-06 | Reliability | Environment rebuildable from code with no manual steps; `plan` shows no drift | Cold-start rebuilds 2026-11-22 and 2026-12-02; T11 |
| NFR-07 | Reliability | Single points of failure are known and documented | One NAT, one web instance, single-AZ RDS, one VPN tunnel (cost choices, report §10) |
| NFR-08 | Usability | Anyone on the team can build, test and switch off the lab with a few commands | `make plan/apply/demo/sleep`; [run-in-your-own-account.md](../guides/run-in-your-own-account.md) |
| NFR-09 | Usability | Every test explains what it proves, where it runs and what result is expected | `scripts/demo-tests.sh` output format |
| NFR-10 | Auditability | Every API call and every infrastructure change is recorded | CloudTrail (all Regions), [change-log.md](../change-log.md) |
| NFR-11 | Maintainability | Code formatted, validated and linted on every push | GitHub Actions `terraform-ci` |
| NFR-12 | Cost | Stay within a 50 USD/month budget | Budget alerts; `make sleep` after every session |
