# Quality Engineering Playbook

How I think about software quality: strategy, risk, automation, metrics, and team practices. Everything here is written against a sample product, the [Toolshop practice application](https://github.com/testsmith-io/practice-software-testing), so the ideas stay concrete without using any real company's data.

> These are opinions backed by reasoning, not rules. Each document explains the trade-offs so you can disagree with them intelligently.

## Who this is for

- Engineers and QA colleagues who want a shared way to talk about quality.
- Hiring managers who want to see how I approach quality, not just the tools I use.
- Anyone setting up a test strategy from scratch.

## Contents

| Area | Document | Status |
|---|---|---|
| Foundations | [Principles](00-principles.md) | Done |
| Strategy | [Test strategy for the sample product](01-test-strategy/test-strategy.md) | Done |
| Strategy | [Risk matrix](01-test-strategy/risk-matrix.md) | Done |
| Strategy | [Test pyramid decisions](01-test-strategy/test-pyramid.md) | Done |
| Automation | [What to automate (and what not to)](02-automation/what-to-automate.md) | Done |
| Automation | [Flaky test policy](02-automation/flaky-test-policy.md) | Done |
| Automation | [Test code standards](02-automation/test-code-standards.md) | Done |
| Metrics | [Quality metrics](03-metrics/quality-metrics.md) | Done |
| Templates | [Bug report](04-templates/bug-report.md), [exploratory charter](04-templates/exploratory-charter.md), [definition of done](04-templates/definition-of-done.md) | Done |
| Team | [Code review checklist](05-team/code-review-checklist.md), [onboarding guide](05-team/onboarding-guide.md) | Done |
| Case studies | Cutting a slow regression suite | Planned |

## Working code

The ideas here are implemented in practice in these repositories:

- [playwright-ts-e2e-framework](https://github.com/DenishaNPatel/playwright-ts-e2e-framework): hybrid UI + API framework with CI, accessibility and visual checks.

## About this repository

- All examples use the Toolshop practice application. No employer or client information is included.
- Numbers and scenarios are illustrative unless a document says otherwise.
