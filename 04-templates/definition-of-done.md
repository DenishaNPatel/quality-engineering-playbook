# Definition of Done

**Status:** Draft v1 · **Last reviewed:** 12/04/2026

A shared, checkable list that says when work is finished. It exists so "done" means the same thing to the developer, the tester, and the product owner. This version is for the sample product and follows the [test strategy](../01-test-strategy/test-strategy.md).

## What makes a good definition of done

- **Short.** If nobody reads it, it does not work. Aim for about ten items.
- **Checkable.** Each item is yes or no. "Well tested" is not checkable; "tests exist at the level the pyramid rules require" is.
- **Agreed by the team**, not handed down by QE or management.
- **Reviewed regularly.** Change it when you learn something, for example after a defect that it should have caught.

## For a change (story or pull request)

- [ ] Acceptance criteria are met and checked against the original request
- [ ] Code is reviewed and approved
- [ ] Tests exist at the right level (see [test pyramid decisions](../01-test-strategy/test-pyramid.md)), and none duplicate a lower-level test
- [ ] New and affected automated tests pass in CI
- [ ] No new flaky tests, and none added to the quarantine list without an owner and a deadline
- [ ] No new critical or serious accessibility violations on changed pages
- [ ] Risky areas (High or Critical on the [risk matrix](../01-test-strategy/risk-matrix.md)) had an exploratory session
- [ ] API documentation updated when an endpoint changed
- [ ] Error cases and empty states handled
- [ ] Logging is useful and exposes no personal data
- [ ] The change is deployable on its own, with no manual steps that are not written down

## For a release

Matches the exit criteria in the test strategy:

- [ ] Full suite passes on all target browsers
- [ ] No open defects in checkout, payment, or authentication
- [ ] Known gaps are listed, and the product owner accepted them in writing
- [ ] Release readiness summary is written (see [quality metrics](../03-metrics/quality-metrics.md))
- [ ] Rollback plan exists and has been checked
- [ ] Monitoring and alerts cover the new behaviour

## Definition of ready (the other side)

Work should not start until it is understood. A change is ready when:

- [ ] The goal and acceptance criteria are written and unambiguous
- [ ] The team has asked "how would we test this?", and testability needs (stable test IDs, controllable data, API access) are known
- [ ] Dependencies are identified
- [ ] The risk level is known, which sets how deep testing goes
- [ ] The work is small enough to finish in one iteration

Asking how something will be tested **before** building it is one of the cheapest ways to prevent defects.

## How to use it

1. Put it where the team works, such as a pull request template or the board.
2. Tick items as part of the work. Do not wait until the end of the iteration.
3. If an item cannot be met, say so and record who accepted the risk. Silently skipping items makes the list meaningless.
4. After a production defect, ask which item should have caught it, and change the list if none would.

## Pull request template

Save this as `.github/pull_request_template.md` in a repository so GitHub fills it in automatically:

```markdown
## What changed and why
[short description]

## How it was tested
- [ ] Unit / API / UI tests added or updated: [list]
- [ ] Exploratory session done (risky changes): [link or n/a]

## Checklist
- [ ] Acceptance criteria met
- [ ] CI is green with no new flaky tests
- [ ] No new critical or serious accessibility issues
- [ ] Docs updated if an endpoint or behaviour changed
```

## Pitfalls

| Pitfall | What happens |
|---|---|
| **Copied from a template without discussion** | Nobody owns it, so nobody follows it |
| **Too long** | People tick boxes without looking |
| **Used as a weapon** | "You did not meet the definition of done" ends collaboration; use it to start a conversation |
| **Never changed** | It slowly stops matching how the team works |
| **Different for every team with no overlap** | Release decisions become hard to compare |