# What to Automate (and What Not To)

**Status:** Draft v1 · **Last reviewed:** 12/04/2026

Automation is an investment: it costs time to build and more time to maintain. This guide helps decide where that investment pays back, using the sample product (Toolshop).

## The core question

> Will this check run often enough, stay stable enough, and protect something important enough to repay the cost of building and maintaining it?

If the honest answer is "probably not," do not automate it. A smaller suite that people trust beats a large one they ignore.

## Decision checklist

Score each candidate. The more "yes" answers, the stronger the case.

| Question | Yes means automate |
|---|---|
| Will it run many times (every pull request, every release)? | Frequency pays back the build cost |
| Is the feature stable, or at least its behaviour? | Less rework when the UI changes |
| Is the outcome deterministic (same input, same result)? | The check can give a clear pass or fail |
| Does it protect a high-risk area? (see the [risk matrix](../01-test-strategy/risk-matrix.md)) | Failures here are expensive |
| Is it tedious or error-prone for a human? | Machines are better at repetition |
| Can it run at a low level (unit or API)? | Cheaper and faster than a UI test |
| Can its data and environment be controlled? | Reliable results |

**Rule of thumb:** four or more "yes" answers, automate. Two or fewer, probably do not. In between, start with an API-level check or a manual note and revisit.

## A quick cost comparison

A rough break-even, using illustrative numbers:

```
Manual check:   5 minutes per run
Runs per month: 40 (every pull request)
Manual cost:    200 minutes a month

Automated:      3 hours to build, plus about 30 minutes a month to maintain
Break-even:     roughly 3 hours / (200 - 30 minutes saved per month), so about 1 month
```

The numbers change by case, but the shape does not: **frequency and stability decide the outcome.** A check that runs twice a year never repays itself. A check that runs on every pull request repays itself within weeks.

Maintenance is the cost most people underestimate. A UI test that breaks on every redesign can cost more to keep alive than the manual checks it replaced.

## Examples from the sample product

| Candidate | Decision | Reasoning |
|---|---|---|
| Registration validation across countries | **Automate (API, data-driven)** | Many cases, deterministic, high frequency, cheap at API level |
| Login with valid and invalid credentials | **Automate (API plus one UI test)** | High risk, runs constantly |
| Full purchase journey | **Automate (one UI test)** | Highest-value path, worth its cost |
| Access to another user's data | **Automate (API)** | High risk, cheap to check, easy to forget manually |
| Cart built through the API shows in the UI | **Automate (hybrid)** | Fast setup, verifies what the user sees |
| Keyboard and screen-reader usability of a new page | **Automate rules, review manually** | Tools catch rule violations; humans judge usability |
| Is the new landing page attractive and on-brand? | **Do not automate** | Subjective; automation cannot judge it |
| Copy and wording review | **Do not automate** | One-off human reading |
| A feature being redesigned next sprint | **Wait** | Tests would be thrown away |
| Third-party payment page behaviour | **Do not automate end to end** | Outside our control; stub it and test our side |
| CAPTCHA or bot-protected flows | **Do not automate** | Designed to block automation; test around it |
| Exploring a brand-new feature for unknown problems | **Do not automate first** | Automation confirms known behaviour; exploration finds unknowns |

## What not to automate

- **One-off checks.** Migrations, a one-time data fix, a single event.
- **Volatile UI.** Anything being redesigned. Wait until it settles.
- **Subjective judgement.** Look and feel, tone of copy, "does this feel fast?"
- **Things you cannot control.** Third-party services, bot protection, real payment providers. Use test doubles or sandbox modes instead.
- **Low-risk, rarely changed pages.** A smoke check at most.
- **Exploration.** Automation cannot discover what nobody thought to check.

## Where in the stack

Once you decide to automate, choose the level with the [test pyramid rules](../01-test-strategy/test-pyramid.md). The cheapest level that gives the confidence wins.

## Automation has a lifecycle

Tests are not permanent. Review them:

| Signal | Action |
|---|---|
| Never failed in a long time and covers a low-risk area | Consider removing it |
| Fails often for reasons unrelated to bugs | Fix it, or quarantine per the [flaky test policy](flaky-test-policy.md) |
| Duplicates a lower-level test | Delete the higher-level copy |
| Takes much longer than its value justifies | Rewrite at a lower level |
| Feature was removed | Delete it with the feature |

A test with no owner and no clear purpose is a liability.

## Honest limits

- The checklist is a conversation starter, not a formula. Experienced judgement still decides edge cases.
- Break-even calculations use estimates, and the estimates are usually optimistic about maintenance.
- Some manual checks are worth keeping manual forever. That is a valid outcome.