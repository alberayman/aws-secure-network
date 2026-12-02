# 2. Literature Review

The DEPI guideline defines this section as the lecturer's evaluation of the project, our suggested
improvements, and the final grading criteria. We also list the published guidance the design is based on.

## 2.1 Feedback & evaluation (lecturer's assessment)

*To be completed after the lecturer's review. We record the feedback here as given, with the action we take.*

| Date | Reviewer | Feedback | Our response / action | Status |
|---|---|---|---|---|
| | | | | |
| | | | | |

## 2.2 Suggested improvements

Areas where the project can be enhanced, from our own review, the rehearsals and the static security scan.
Each one is also in [final-report.md §10](../final-report.md).

| Area | Current (lab) | Improvement | Why |
|---|---|---|---|
| Availability | One NAT gateway, one web instance, single-AZ RDS | NAT per AZ, Auto Scaling group across 2 AZs, RDS Multi-AZ | Remove single points of failure |
| Hybrid link | One VPN tunnel configured, one customer gateway | Both tunnels and two customer gateways; Direct Connect for steady traffic | Survive a tunnel or router failure |
| Encryption to the origin | CloudFront → ALB over HTTP (no domain) | ACM certificate on the ALB, or CloudFront VPC origins with an internal ALB | Encrypt the last hop |
| Inspection | Security groups, NACLs, DNS Firewall | AWS Network Firewall in a central inspection VPC, egress domain allow-list | Inspect and filter traffic content |
| Logging | Logs in the same account, SSE-S3 | Separate log-archive account, S3 Object Lock, customer-managed KMS keys | Attackers in the workload account cannot erase evidence |
| Identity | IAM user with MFA and an access key | IAM Identity Center with short-lived credentials; one IAM role per workload | No long-lived keys; containment can revoke one workload's sessions |
| Delivery | Plans reviewed by hand; all commits pushed straight to `main` | Feature branches + pull requests; plan in CI with OIDC (no stored keys) and required reviewers | Peer review and an audit trail for every change |
| Static analysis | Checkov in soft-fail mode, 84 findings | Fix the real findings, document exceptions in code, switch to hard-fail | New findings block the merge |
| Containment | Manual: Terraform plan, approval, apply (≈ 1–2 min) | Pre-approved automated quarantine with a human approval step | Faster response at night and at scale |
| Hygiene | Default VPC still exists; test page shows the internal hostname | Delete the default VPC; do not expose internal names | Reduce attack surface and information leakage |

## 2.3 Final grading criteria

*To be completed from DEPI's official breakdown (documentation, implementation, testing, presentation).*

| Criterion | Weight | Where we address it |
|---|---|---|
| Documentation | | This folder, [final-report.md](../final-report.md), week READMEs |
| Implementation | | [`terraform/`](../../terraform), [05-implementation.md](05-implementation.md) |
| Testing | | [06-testing-qa.md](06-testing-qa.md), [demo-test-plan.md](../demo-test-plan.md) |
| Presentation | | [07-final-presentation.md](07-final-presentation.md), [demo-script.md](../demo-script.md) |

## 2.4 Reference material the design follows

| Source | What we took from it |
|---|---|
| AWS Well-Architected Framework – Security Pillar | Defence in depth, traceability, least privilege, automated security controls |
| AWS whitepaper *Building a Scalable and Secure Multi-VPC AWS Network Infrastructure* | Hub-and-spoke with Transit Gateway, VPC peering vs TGW, PrivateLink, centralised egress and endpoints |
| AWS Transit Gateway documentation – design best practices | Dedicated attachment subnets, separate route tables for segmentation |
| AWS whitepaper *AWS Best Practices for DDoS Resiliency* | CloudFront + WAF at the edge, rate-based rules, origin protection |
| AWS Security Incident Response Guide | Prepare → detect → investigate → contain → recover; preserve evidence before containment |
| NIST SP 800-61 (Computer Security Incident Handling Guide) | Incident life cycle used in the IR runbook |
| CIS AWS Foundations Benchmark | Default security group closed, no SSH from the internet, CloudTrail in all Regions |
