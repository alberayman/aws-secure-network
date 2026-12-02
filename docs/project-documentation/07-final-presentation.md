# 7. Final Presentation & Reports

## 7.1 User manual

The project has two kinds of users. **Website visitors** only open the project website in a browser; there is
nothing to install or configure. **Operators** (engineers and security analysts) build, test and run the
environment. The operator manual is:

| Task | Where |
|---|---|
| Build the project in your own AWS account, step by step | [run-in-your-own-account.md](../guides/run-in-your-own-account.md) |
| Learn each stage (console first, then Terraform) | [Guide 0](../guides/00-getting-started.md) and guides for [stage 1](../guides/week1-vpc-core.md), [2](../guides/week2-connectivity.md), [3](../guides/week3-edge-security.md), [4](../guides/week4-detection-ir.md) |
| Day-to-day commands | [05-implementation.md §5.3](05-implementation.md) and `make help` |
| Respond to an incident | [IR runbook](../runbooks/ir-runbook.md) |
| Run the live demo | [demo-script.md](../demo-script.md) (pre-flight checklist, running order, fallbacks, likely questions) |

**Daily operation in five commands**

```bash
export AWS_PROFILE=secnet
make plan            # read the plan line; add a change-log row; approve
make apply
make vpn-setup && make demo ARGS="--auto"
make sleep           # always at the end of the session
```

## 7.2 Technical documentation

| Topic | Document |
|---|---|
| System architecture | [final-report.md §2](../final-report.md), [architecture diagrams](../architecture/README.md), [04-system-analysis-design.md](04-system-analysis-design.md) |
| Network plan and routing | [cidr-plan.md](../architecture/cidr-plan.md), [route-tables.md](../architecture/route-tables.md) |
| Design decisions and trade-offs (D1–D15) | [final-report.md §8](../final-report.md), [week2/terraform-design.md](../week2/terraform-design.md) |
| Data schema (flow-log table, data stores) | [04-system-analysis-design.md §4.2](04-system-analysis-design.md) |
| Per-stage write-ups and evidence | [week1](../week1/README.md) · [week2](../week2/README.md) · [week3](../week3/README.md) · [week4](../week4/README.md) · [evidence checklist](../evidence/CHECKLIST.md) |
| Incident report IR-001 | [final-report.md §6](../final-report.md), [IR-001 timeline](../incidents/IR-001-timeline.md) |
| Cost and clean-up | [final-report.md §9](../final-report.md) |
| Change history | [change-log.md](../change-log.md) |
| API documentation | Not applicable: the project exposes no API of its own (see [04 §4.6](04-system-analysis-design.md)) |

## 7.3 Project presentation

| Item | Detail |
|---|---|
| Final report | [final-report.md](../final-report.md): executive summary, architecture, the four stages, design-only components, decisions and trade-offs, cost, lessons learned, production next steps |
| Slide deck | 20 slides: team, problem, what we built, architecture, defence layers, the four stages, traffic flows, live demo, IR-001 detection and containment, proof, how we worked, lessons, production next steps, project roadmap. PDF: [final-presentation.pdf](../presentation/final-presentation.pdf) |
| One-page summary | [project-roadmap.png](../architecture/project-roadmap.png) |
| Live demo | Full project test in about 28 minutes: IR-001 attack in the background, 35 automated tests, detection emails, Athena investigation, evidence snapshot, containment with the site up, CloudTrail audit ([demo-script.md](../demo-script.md)) |
| Challenges → solutions | Bug reports B1–B16 in [06-testing-qa.md §6.3](06-testing-qa.md) and lessons learned in [final-report.md §10](../final-report.md) |
| Outcomes | 35/35 automated tests; IR-001 detected in ≈ 1 min (alarms) and ≈ 3 min (GuardDuty) and contained without downtime; every change logged; rebuildable from code in under 30 minutes |

## 7.4 Video demonstration (optional)

*Not recorded yet.* If time allows, record the 2026-12-04 demo or a rehearsal run (screen + voice, about 5
minutes: website, `make demo --auto`, the alert emails, containment) and link it here. Blur public IP addresses,
emails and the VPN details before publishing.
