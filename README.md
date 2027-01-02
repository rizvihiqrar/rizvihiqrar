# Iqrar Rizvi

**I make software releases and support work safer: release checks, enablement guides and automated tests that catch problems before customers do.** Playwright · TypeScript · API testing · CI/CD · Greater Toronto Area · [LinkedIn](https://www.linkedin.com/in/iqrar-rizvi)

- **At work, I cut a week of manual regression to an automated run of 1 to 3 hours.**
- **AI-written tests: the review caught one that checked nothing** while the runner reported it as passing.
- **Browsing p95 from 67 ms to 1 ms** after load testing found logins freezing the API.

[![CI](https://github.com/rizvihiqrar/qa-automation-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/rizvihiqrar/qa-automation-platform/actions/workflows/ci.yml)
[![Automated checks](https://img.shields.io/badge/automated%20checks-~8%2C890-2ea44f)](https://github.com/rizvihiqrar/qa-automation-platform)
[![Live dashboard](https://img.shields.io/badge/live-CI%20dashboard-0969da)](https://rizvihiqrar.github.io/qa-automation-platform/)

## Start here

- [**Portfolio site**](https://iqrar-rizvi.github.io/): enablement, training, test automation, product and art work
- [**CI dashboard**](https://rizvihiqrar.github.io/qa-automation-platform/): live pass rate, run time and flaky results
- [**AI-written-code scoreboard**](https://github.com/rizvihiqrar/qa-automation-platform/blob/main/docs/ai-written-code/scoreboard.md): which test caught each mistake
- [**A root-cause write-up**](https://github.com/rizvihiqrar/qa-automation-platform/blob/main/docs/rca/01-login-hashing-blocked-the-api.md): why one login slowed every other request

### See it running

| [![CI dashboard: pass rate and run time of the last CI runs](images/dashboard.png)](https://rizvihiqrar.github.io/qa-automation-platform/) | [![Traceability matrix: every API requirement with its test cases and latest results](images/traceability.png)](https://rizvihiqrar.github.io/qa-automation-platform/reports/traceability/) |
|---|---|
| **CI dashboard**: rebuilt after every run, with [test reports](https://rizvihiqrar.github.io/qa-automation-platform/reports/) | **Traceability matrix**: each API requirement, its cases and their latest result |

[![Cypress running the test "a double click on Transfer moves the money once, on both accounts" against the banking UI. The test types a transfer of 0.750 KWD and double-clicks Transfer. The command log shows a single POST to /transfers returning 201. The page then shows the confirmation, a balance of 1.250 and one new entry in the statement.](images/double-click-transfer.gif)](https://github.com/rizvihiqrar/qa-automation-platform/blob/main/packages/banking-api/cypress/e2e/idempotency.cy.ts)

*A double click on Transfer in the banking UI. The Cypress log shows one request, and the money moves once. The recording is slowed down about 5 times so each step can be seen.*

---

## About me

QA Analyst with QA automation experience (Playwright, TypeScript, Azure DevOps, GitHub Actions, AI-assisted test generation) and 7+ years across support, training and QA, including bug replication and troubleshooting. I owned a 152-test Playwright regression suite running in Azure DevOps pipelines, with multi-environment validation, production deployments and the full defect lifecycle. Lately I build enablement and operations tools (release gates, playbooks, docs checks, support workflows) on mock data.

**For enablement and operations roles:** the [Workbench](https://iqrar-rizvi.github.io/workbench/) of small tools (a release gate, a routing test bench, a docs claim and omitted-step finder), the [success enablement playbook](https://iqrar-rizvi.github.io/enablement/playbook/) with checks that read the guides, and [Applecroft](https://github.com/iqrar-rizvi/applecroft), a mock company whose data problems the checks catch.

**For QA analyst roles:** a [test plan](https://github.com/rizvihiqrar/qa-automation-platform/blob/main/docs/test-strategy/test-plan.md) where every case traces to a rule, a [requirement review](https://github.com/rizvihiqrar/qa-automation-platform/tree/main/docs/requirement-review) that read 43 acceptance criteria for what they leave out, a [sample bug report](https://github.com/rizvihiqrar/qa-automation-platform/blob/main/packages/defect-report-linter/examples/good-report.md), and [exploratory testing sessions](https://github.com/rizvihiqrar/qa-automation-platform/tree/main/packages/exploratory-session-tracker/sessions).

---

## Key projects

The main project runs about 8,890 automated checks on every merge and every night, and each project opens with a plain-English summary.

| Project | What it is | Checks |
|---|---|---:|
| [**Workbench**](https://github.com/iqrar-rizvi/workbench) | Small browser tools for enablement and release work: Release Triage turns a release summary into the notes, KB update and training a change needs, Release Gate gives a GO or NO-GO with the reasons, Story Readiness scores a user story before work starts, a form-template linter checks print forms, a test-evidence pack turns results into one PDF, three more tools balance test shards by time, audit image slots and draw tests as diagrams, and three newest ones check a Jira or Linear export for workflow hygiene, compare two sort orders with a noise check and list only the differences between an old and a new version. | 87 |
| [**Applecroft**](https://github.com/iqrar-rizvi/applecroft) | A mock HVAC company with five built-in data faults, the checks that catch them, five SOPs, Excel and PDF reports, a report library, a report-versus-SQL checker, a cross-check page, a morning brief, a contract renewal tracker, a print-form previewer, a billing data checker, an equipment age and warranty map and a page that shows the results to five roles. | 206 |
| [**success-enablement-playbook**](https://github.com/rizvihiqrar/success-enablement-playbook) | A docs-as-code enablement playbook for an imaginary product, with a workflow that opens a review task when a customer-facing change ships, and a practice simulator. | 14 |
| [**qa-automation-platform**](https://github.com/rizvihiqrar/qa-automation-platform) | My largest project: 74 testing tools and test suites in one repository, with one CI pipeline. Browser and API tests, performance and security testing, test design, SQL data checks, HR and payroll data conversion checks, purchasing, inventory and shipping checks, and AI-assisted testing, each with its own README and results. | ~3,520 |
| [**data-analysis-portfolio**](https://github.com/rizvihiqrar/data-analysis-portfolio) | Eight small data-analysis projects: cleaning, funnel, A/B test, retention, a dashboard check, Citi Bike trips, a DuckDB speed test and AI feedback themes checked against a fixed list. Real public data where it is open, mock where not. | 88 |
| [cicd-pipeline-demo](https://github.com/rizvihiqrar/cicd-pipeline-demo) | One small API delivered by the same pipeline on GitHub Actions, GitLab CI and Azure DevOps: code checks, unit and integration tests, and a deployment step that needs approval, plus checks on the workflows themselves (no stored cloud keys, gated deploys), a keyless-login demo, an approval-gate drill and a Terraform pipeline. | 124 |

Three earlier suites ([accessibility](https://github.com/rizvihiqrar/accessibility-test-suite), [Playwright end-to-end](https://github.com/rizvihiqrar/playwright-demo-suite), [API](https://github.com/rizvihiqrar/api-test-suite)) are archived. Their work continues, in more depth, inside the main project.

**Beyond test code:** my [portfolio site](https://iqrar-rizvi.github.io/) also holds [training courses](https://iqrar-rizvi.github.io/#training), with lesson plans, quizzes and scoring guides, and [product case studies](https://iqrar-rizvi.github.io/#product) on deciding what to build, what to test and what to tell customers. The sample data in both is mock. It also has a small app, [Release Triage](https://iqrar-rizvi.github.io/apps/release-triage/), that works out which release notes, guides and replies a change needs.

---

## Selected results

- **A performance bug found by load testing.** Load testing showed every login froze the API for about 70 ms. I moved password hashing off the main thread, and browsing p95 dropped from 67 ms to 1 ms. ([details](https://github.com/rizvihiqrar/qa-automation-platform/blob/main/docs/rca/01-login-hashing-blocked-the-api.md))
- **AI-written code, tested like code from an unknown author.** An AI wrote a discount-code feature, and the 165 tests that already existed missed all 7 of its mistakes. A code review, designed tests and property-based tests found every one. ([details](https://github.com/rizvihiqrar/qa-automation-platform/blob/main/docs/ai-written-code/scoreboard.md))
- **A banking API where every cent is exact.** I count money in whole cents, so three deposits of 0.10 make exactly 0.30. A transfer sent twice with the same key moves the money once, even after a double click in the browser. ([details](https://github.com/rizvihiqrar/qa-automation-platform/tree/main/packages/banking-api))
- **AI-written tests, reviewed before they count.** 42 of 43 generated browser tests passed on their first run. My review step caught one test with no assertion that the test runner still reported as passing. ([details](https://github.com/rizvihiqrar/qa-automation-platform/tree/main/packages/ai-test-generator))
- **Test design that found what other tests missed.** Cases built with named test design techniques found 9 defects that the 38 existing tests had passed. One of them let a delivered order go back to pending. ([details](https://github.com/rizvihiqrar/qa-automation-platform/tree/main/docs/test-strategy))
- **Security testing of an API.** An access-control matrix showed that any customer could change product prices and read every account. I fixed both, and an OWASP ZAP scan now runs in CI. ([details](https://github.com/rizvihiqrar/qa-automation-platform/tree/main/packages/qa-practice-api#security-scan))

---

## How I work

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/workflow-dark.svg">
  <img alt="An AI-driven development lifecycle. Inception: requirements reviewed and gaps fixed before any code. Construction: AI writes the code from the reviewed spec, quick checks run in about 1.5 minutes, and a person reviews it against the spec and merges it; a failed check goes back to be fixed. Operations: the full test run on main and every night, results published to a dashboard and test reports, and a release gate that deploys only on GO." src="images/workflow-light.svg" width="100%">
</picture>

<sub>An AI-driven development lifecycle (AI-DLC): AI drafts and builds, people decide, and tests prove it.</sub>

- **AI drafts and people decide.** Requirements are reviewed before code is written. AI-written code is read against the spec, and designed tests decide whether it merges.
- **Every change goes through a pull request.** It merges only when CI is green.
- **Green is not proof.** Several checks here once passed while checking nothing, such as a test with no assertion that the runner still reported as passing. When I fix a bug, I put it back once to show that the new test fails.
- **I write it down.** Bugs get [root-cause write-ups](https://github.com/rizvihiqrar/qa-automation-platform/tree/main/docs/rca). Flaky tests get [statistics](https://github.com/rizvihiqrar/qa-automation-platform/tree/main/packages/flaky-test-analyzer#how-sure-are-we-run-to-run-variance) instead of guesses. Each project says what it doesn't cover yet.

---

<details>
<summary><b>What I do</b></summary>

- **Automated testing** of web apps and APIs (Playwright, BDD with Cucumber, API contract checks against OpenAPI, and Python with pytest)
- **CI/CD pipelines** that run tests on every change and block a release with a clear reason when something fails
- **Performance testing** with k6 and JMeter, with pass/fail limits set from measurements
- **Security and accessibility testing**: access-control tests, OWASP ZAP, and WCAG/AODA audits with axe-core
- **Test design and analysis**: test strategies, test plans, traceability, requirement reviews, root-cause analysis
- **SQL data checks** that find records that don't add up and list the exact rows
- **AI-assisted testing**: using AI to draft tests and code, then reviewing and testing what it produces

</details>

---

## Roadmap

| Item | Status |
|---|---|
| [Testing money in software](https://github.com/rizvihiqrar/qa-automation-platform/tree/main/packages/money-course): a course on the banking API; the pilot is next | Building |
| [Evidence pack](https://github.com/rizvihiqrar/qa-automation-platform/tree/main/packages/evidence-pack), [Story Readiness](https://iqrar-rizvi.github.io/workbench/#/story-readiness) and the [Applecroft](https://github.com/iqrar-rizvi/applecroft) report library, report-versus-SQL checker and cross-check page; all on mock data | Done, December 2026 |
| [Free DevOps toolchain](https://github.com/rizvihiqrar/qa-automation-platform/tree/main/packages/release-pipeline): Linux drill, Git habits, Python ops tools, Docker, a release pipeline, Kubernetes, Terraform, monitoring and a GitOps demo, all on a mock service | Done, December 2026 |
| [Enablement and operations additions](https://github.com/rizvihiqrar/success-enablement-playbook): five more playbook guides (escalation coaching, roadmap write-up, trade-offs, statement of work, training audit), [four help desk home labs](https://github.com/rizvihiqrar/training-portfolio/tree/main/05-help-desk-labs), [DevOps pipeline checks](https://github.com/rizvihiqrar/cicd-pipeline-demo), a [C# Playwright starter](https://github.com/rizvihiqrar/csharp-playwright-starter), and two new Workbench tools plus two Applecroft pages; all on mock data | Done, December 2026 |
| The same tests written in Selenium and Playwright, run in CI, with what each makes easy or hard ([main project](https://github.com/rizvihiqrar/qa-automation-platform)) | Planned |

---

<details>
<summary><b>Tools I use</b></summary>

**Testing:** Playwright, Cypress, pytest, TypeScript, JavaScript, Python, Jest, Cucumber (BDD), k6, Apache JMeter, Postman and Newman, Pact (contract testing), fast-check (property-based testing), Stryker (mutation testing), axe-core, OWASP ZAP

**Pipelines:** GitHub Actions, Azure DevOps, GitLab CI, Docker

**Other:** Node.js, React, PostgreSQL, Sentry, OpenTelemetry, REST APIs, OpenAPI, FastAPI, SQL, Excel (openpyxl), Jira, Git, Agile/Scrum, defect tracking

</details>

---

## Contact

[Let's talk on LinkedIn](https://www.linkedin.com/in/iqrar-rizvi), email [iqrar.h.rizvi@gmail.com](mailto:iqrar.h.rizvi@gmail.com), or send a message here on GitHub.
