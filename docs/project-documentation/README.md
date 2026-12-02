# Project documentation – DEPI guideline structure

**Secure AWS Network Architecture & Hybrid Connectivity** · DEPI – Digital Egypt Pioneers Initiative
Track: Infrastructure & Security – AWS Security Cloud Computing · Group **ONL5_ISS11_G1** · Project 2
Repository: `github.com/alberayman/aws-secure-network` · Document date: 2026-12-02

This folder follows the DEPI *Project Documentation Guidelines* section by section. Most of the project's
documentation already lives elsewhere in the repository; these pages summarise it under the guideline's
headings and link to the detailed source instead of copying it. A combined PDF of the seven sections is in
[`project-documentation.pdf`](project-documentation.pdf).

> **Note on scope.** This is an *infrastructure and security* project, not an application. Guideline items
> written for software projects (ER diagram, class diagram, UI wireframes, API documentation, packaged
> executables) are answered with their infrastructure equivalent, and each page says so where it applies.
> Nothing is presented as built if it was not built.

## Guideline item → where it is answered

| # | Guideline section | DEPI due date | File | Main existing sources |
|---|---|---|---|---|
| 1 | Project Planning & Management | 16 Oct 2026 | [01-project-planning.md](01-project-planning.md) | [team-roles.md](../team-roles.md), [plan-to-final.md](../plan-to-final.md), [change-log.md](../change-log.md) |
| 2 | Literature Review | 16 Oct 2026 | [02-literature-review.md](02-literature-review.md) | [final-report.md §10](../final-report.md) |
| 3 | Requirements Gathering | 16 Oct 2026 | [03-requirements.md](03-requirements.md) | [evidence/CHECKLIST.md](../evidence/CHECKLIST.md) (booklet deliverables) |
| 4 | System Analysis & Design | 6 Nov 2026 | [04-system-analysis-design.md](04-system-analysis-design.md) | [architecture/](../architecture/README.md), [final-report.md §2, §8](../final-report.md) |
| 5 | Implementation (Source Code & Execution) | 30 Nov 2026 | [05-implementation.md](05-implementation.md) | [`terraform/`](../../terraform), [run-in-your-own-account.md](../guides/run-in-your-own-account.md) |
| 6 | Testing & Quality Assurance | 4 Dec 2026 | [06-testing-qa.md](06-testing-qa.md) | [demo-test-plan.md](../demo-test-plan.md), [`scripts/demo-tests.sh`](../../scripts/demo-tests.sh) |
| 7 | Final Presentation & Reports | 4 Dec 2026 | [07-final-presentation.md](07-final-presentation.md) | [final-report.md](../final-report.md), [demo-script.md](../demo-script.md) |

These pages were written on 2026-12-02 from the project record (commit history, change log, test logs). Dates
inside them are the dates things actually happened, not the guideline due dates.

## The project on one page

![Project roadmap](../architecture/project-roadmap.png)
