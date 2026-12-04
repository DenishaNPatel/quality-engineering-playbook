# Quality Engineering Playbook

How I think about software quality: strategy, risk, automation, metrics, and team practices. Everything here is written against a sample product, the [Toolshop practice application](https://github.com/testsmith-io/practice-software-testing), so the ideas stay concrete without using any real company's data.

> These are opinions backed by reasoning, not rules. Each document explains the trade-offs so you can disagree with them intelligently.

## Where to start

- **Short on time (10 minutes):** [Principles](00-principles.md), then the [case study](06-case-studies/slow-regression-suite.md).
- **Setting up testing on a new product:** [Test strategy](01-test-strategy/test-strategy.md), [risk matrix](01-test-strategy/risk-matrix.md), then [test pyramid decisions](01-test-strategy/test-pyramid.md).
- **Running a team:** [Flaky test policy](02-automation/flaky-test-policy.md), [quality metrics](03-metrics/quality-metrics.md), [onboarding guide](05-team/onboarding-guide.md).
- **Just want something to copy:** [Templates](04-templates/).

## Contents

| Area | Document |
|---|---|
| Foundations | [Principles](00-principles.md) |
| Strategy | [Test strategy for the sample product](01-test-strategy/test-strategy.md) |
| Strategy | [Risk matrix](01-test-strategy/risk-matrix.md) |
| Strategy | [Test pyramid decisions](01-test-strategy/test-pyramid.md) |
| Automation | [What to automate (and what not to)](02-automation/what-to-automate.md) |
| Automation | [Flaky test policy](02-automation/flaky-test-policy.md) |
| Automation | [Test code standards](02-automation/test-code-standards.md) |
| Metrics | [Quality metrics](03-metrics/quality-metrics.md) |
| Templates | [Bug report](04-templates/bug-report.md), [exploratory charter](04-templates/exploratory-charter.md), [definition of done](04-templates/definition-of-done.md) |
| Team | [Code review checklist](05-team/code-review-checklist.md) |
| Team | [Onboarding guide](05-team/onboarding-guide.md) |
| Case study | [Cutting a slow regression suite](06-case-studies/slow-regression-suite.md) |

## Working code

The ideas here are implemented in these repositories:

- [playwright-ts-e2e-framework](https://github.com/DenishaNPatel/playwright-ts-e2e-framework): hybrid UI + API framework with CI, accessibility and visual checks.

More frameworks and suites will be linked here as they are published.

## Sources and influences

Ideas I did not invent, and where to read more:

- The **test pyramid** is usually credited to Mike Cohn.
- The **charter format** and session practices for exploratory testing come from the exploratory testing community. Elisabeth Hendrickson's *Explore It!* and the session-based test management work of James and Jonathan Bach are good starting points.
- The **SFDIPOT** mnemonic is James Bach's.
- The warning about metrics that become targets is commonly known as **Goodhart's law**.

## About this repository

- All examples use the Toolshop practice application. No employer or client information is included.
- Numbers and scenarios are illustrative unless a document says otherwise, and the case study is a constructed scenario.
- Documents are living drafts. Each shows when it was last reviewed.

## Using it

Copy, adapt, and use anything here. If it helps, I'd like to hear how. Improvements and disagreements are welcome through issues and pull requests.
