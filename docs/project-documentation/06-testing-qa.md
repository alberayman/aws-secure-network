# 6. Testing & Quality Assurance

## 6.1 Test plan

The complete test plan, with the exact command, expected result and evidence file for every test, is
[demo-test-plan.md](../demo-test-plan.md). Each test proves one security claim; a request that is **blocked**
counts as a pass when blocking is the expected result.

| Level | What is tested | How |
|---|---|---|
| Static (every push) | Formatting, syntax and provider schema, lint rules, security misconfigurations | GitHub Actions: `terraform fmt -check`, `validate`, TFLint, Checkov |
| Plan review (every change) | What will be created, changed, destroyed; no drift | `terraform plan` read before every apply (T11); change log |
| End-to-end, automated | 35 checks against the live environment, from the internet, from inside AWS (Session Manager) and through the AWS API | `make demo ARGS="--auto"` (`scripts/demo-tests.sh`) |
| Drills (they change something, so they are run deliberately and reverted) | Drift detection (T6), NACL deny on TGW traffic (T21b), geo-block (T32), WAF alarm email (T33), GuardDuty alert routing (T50), session log review (T51) | Planned, approved and logged like any change |
| Scenario | Incident IR-001: attack, detect, investigate, preserve, contain, audit, recover (T35–T40) | `make ir-simulate`, runbook |
| Acceptance | The user stories in [03-requirements.md §3.2](03-requirements.md), each linked to the test that accepts it | Demo on presentation day |

### Test cases by stage

| Stage | Tests | Examples of expected outcomes |
|---|---|---|
| 1 – VPC core | T1–T13 | site 200 through the edge; DB port blocked from the internet; no public IP on the web server; shell without SSH; default SG empty; CloudTrail logging; budget in place |
| 2 – Connectivity | T14–T26 (T22–T25 Client VPN: design only) | hub ↔ spokes reachable; peering not transitive; IPsec tunnel UP; office → Spoke B blocked; spokes have no internet; PrivateLink port 80 open, 22 closed; flow logs on every VPC |
| 3 – Edge | T27–T34, T1b, T29b | S3 direct 403; SQLi and XSS 403 on the site and the app; flood rate-limited; geo-block; ALB direct gets no answer; private DNS + health check |
| 4 – Detection & IR | T35–T51 | alarms and GuardDuty email; Athena investigation; evidence snapshot; containment with site up; CloudTrail audit; DB isolated; DNS Firewall blocks; Config rules compliant; TLS enforced |

## 6.2 Automated testing

`scripts/demo-tests.sh` reads the Terraform outputs, then runs each test and prints what it **proves**, where it
**runs**, the **command**, the **expected** result and the **result**, followed by a summary and a log file.
Options: `--auto` (no pauses), `--only T1,T17`, `--week 2`, `--slow`, `--with-plan` (adds the drift check).

**Latest results**

| Date (UTC) | Run | Result | Log |
|---|---|---|---|
| 2026-11-22 | Full regression after the rebuild, DNS Firewall in BLOCK | 35 passed · 0 failed · 1 skipped | `demo-run-20261122-*.log` |
| 2026-12-02 14:06 | Full regression after a cold-start rebuild | 35 passed · 0 failed · 1 skipped | `demo-run-20261202-1406.log` |
| 2026-12-02 14:21 | Full regression during the IR-001 rehearsal (≈ 3 min run) | 35 passed · 0 failed · 1 skipped | `demo-run-20261202-1421.log` |
| 2026-12-02 14:38 | T39 after containment | 1 passed | `demo-run-20261202-1438.log` |

The one skip in a full run is T39 by design: it can only pass while the victim is isolated, so it runs on its own
after containment. Logs are kept locally and excluded from Git (they contain public IP addresses).

**IR-001 rehearsal, 2026-12-02** – attack finished 14:15:50 UTC:

| Step | Result |
|---|---|
| Detection | Spoke A SSH and rejected-flows alarms 14:16, hub SSH alarm 14:17, GuardDuty `Backdoor:EC2/C&CActivity.B!DNS` (severity 8) 14:19 |
| Investigation | Athena query 15: 165 rows; ACCEPT on the victim's interface, REJECT on Spoke A's, port 22 attempts |
| Preservation | Snapshot `snap-0eb17a4b0c3965f2f` (14:33:15) before containment |
| Containment | Plan 0 add / 2 change / 0 destroy; T39 PASS: quarantine SG, 2 NACL deny rules, web → victim ping fails, website 200 |
| Audit | CloudTrail: CreateTags 14:38:35, ModifyNetworkInterfaceAttribute 14:38:36, CreateNetworkAclEntry ×2 14:38:38–39 |

## 6.3 Bug reports – issues found and how they were resolved

| # | Found | Issue | Root cause | Resolution | Status |
|---|---|---|---|---|---|
| B1 | Stage 1 | NACL existed but protected nothing | Created without subnet association | Association in code; tested by T9 | Fixed |
| B2 | Stage 1 | Web server user data silently failed | Leading spaces in the heredoc | Fixed the script; T1 checks the page | Fixed |
| B3 | Stage 1 | Budget showed 0 USD, alerts would never fire | Credits netted out by default | `include_credit = false`, `include_refund = false` | Fixed |
| B4 | Stage 1 | CloudWatch metric filters did not count | Filter definition (namespace / dimensions) | Fix-up apply 2026-10-05 | Fixed |
| B5 | Stage 2 | NLB could not get a security group | An NLB only accepts a security group at creation | Created with one from the start | Fixed |
| B6 | Stage 2 | PrivateLink connection not accepted during apply | Acceptance raced the endpoint creation | 120-second wait in code; proven on rebuild | Fixed |
| B7 | Stage 2 | NACL did not filter Transit Gateway traffic | NACLs are not evaluated in the TGW attachment's own subnet | Dedicated /28 attachment subnets (D1); NACL deny drill T21b | Fixed |
| B8 | Stage 2 | Office could reach Spoke B | One TGW routing domain | Separate hub / spokes / on-prem route tables (D5); T18 | Fixed |
| B9 | Stage 2 | Every plan wanted to replace instances | New AMI published by AWS | `ignore_changes = [ami]` | Fixed |
| B10 | Demo test T7 | Account default SG allowed SSH from 0.0.0.0/0 | Default VPC outside the project | Rule revoked (2026-11-21), logged | Fixed |
| B11 | Stage 4 | AWS Config: default SG NON_COMPLIANT | Default VPC's default SG still had AWS's built-in rules | Brought under Terraform with no rules; Config COMPLIANT 2 min later; T46 made strict | Fixed |
| B12 | Stage 4 | GuardDuty forced a replacement on every plan | Provider drift on a feature AWS manages | `ignore_changes` on the feature configuration | Fixed |
| B13 | IR-001 | Security group swap did not cut the attacker's existing connections | Security groups are stateful (tracked connections) | NACL deny in/out for the host added to containment | Fixed |
| B14 | CI | Runs #19 and #20 failed | A file not formatted; an unused variable | `terraform fmt`; variable removed; runs #21–#25 green | Fixed |
| B15 | CI security scan | 84 Checkov findings | Mostly false positives (Checkov cannot follow references across modules) and accepted lab trade-offs (KMS keys, Multi-AZ, retention); 3 small real fixes | Triage: fix the 3, record justified exceptions in code, then switch to hard-fail | **Open** |
| B16 | Rehearsal | Demo took 45 min against a 28-min plan | Pauses between steps | Copy-paste command sheet; talk over fixed waits (CloudTrail ≈ 5 min) | **Open** |

Details for B1–B9 are in the week READMEs ([week1](../week1/README.md), [week2](../week2/README.md)); B10–B13 in
[week4/README.md](../week4/README.md) and the [IR runbook](../runbooks/ir-runbook.md).
