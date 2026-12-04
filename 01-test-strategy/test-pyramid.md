# Test Pyramid Decisions

**Status:** Draft v1 · **Last reviewed:** 12/04/2026

Where a check lives decides how fast, stable, and informative it is. This document sets the rules for choosing the level, using the sample product.

## The shape

```
            /\
           /  \        UI end-to-end   few, slow, closest to the user
          /----\
         /      \      API / integration   many, fast, precise
        /--------\
       /          \    Unit   most, fastest, cheapest to fix
      /____________\
```

More checks sit at the bottom because they are cheaper to write, faster to run, and point straight at the cause of a failure. The top has fewer, because each end-to-end test is slower, more fragile, and usually fails for reasons that take time to diagnose.

## The decision rule

Ask these in order and stop at the first "yes":

1. **Can a unit test show it?** (a calculation, a validation rule, a mapping) → write a unit test.
2. **Can an API test show it?** (a business rule, authorization, an error response, data persisted correctly) → write an API test.
3. **Does it need the browser?** (rendering, navigation, a user journey, front-end validation, cross-browser behaviour) → write a UI test, kept to a minimum.
4. **Does it need both?** (data created by API, displayed by UI) → write a hybrid test: set up through the API, verify in the UI.

If a lower level already covers the logic, the UI test only proves the pieces are wired together.

## Applying it to the sample product

| Question we want answered | Level | Why |
|---|---|---|
| Does the order total add up correctly with several items? | Unit (and API) | Pure calculation: no browser needed |
| Is a postal code accepted or rejected correctly for each country? | API, data-driven | Many cases, each one fast and exact |
| Does a user see an error when their postal code is wrong? | UI, one test | Proves the message reaches the screen |
| Can user A read user B's cart or orders? | API | An authorization rule, and the UI adds nothing |
| Can a customer search and open a product? | UI, one journey | A real user path through the browser |
| Does a cart built through the API show up on the checkout page? | Hybrid | Fast setup via the API, UI verifies what the user sees |
| Is the login form usable with a keyboard and labelled? | Automated axe scan plus manual check | Automation catches rules; humans catch usability |
| Does the layout of the login form change unexpectedly? | Visual, component-level | Stable component, deterministic output |
| Does a full purchase work end to end? | UI, one journey | The single most valuable path, kept narrow |

## How many at each level?

A rule of thumb, not a target to hit: most automated checks at the unit and API levels, a small minority at the UI level. In practice, keep the number of UI journeys small enough that:

- the full UI suite runs in a few minutes in parallel,
- every UI test maps to a distinct user journey,
- a failure at the UI level is rare and always worth investigating.

If the UI layer keeps growing, ask what each new test proves that a lower-level test does not.

## Anti-patterns

| Anti-pattern | What it looks like | Why it hurts |
|---|---|---|
| **Ice cream cone** | Many UI tests, few API tests, almost no unit tests | Slow, flaky, expensive to maintain |
| **Hourglass** | Unit tests and UI tests but nothing in between | Integration bugs slip through to the slowest layer |
| **UI test for a rule** | Ten browser tests for ten validation cases | One API test with ten data rows is faster and clearer |
| **Duplicate coverage** | The same rule checked at every level | Multiplies maintenance, adds no confidence |
| **Setup through the UI** | Clicking through registration to create a user for every test | Slow and breaks for reasons unrelated to the test's goal |

## Trade-offs and honest notes

- **The pyramid is a heuristic, not a law.** For a front-end-heavy application, some teams use a "testing trophy" with more integration-level checks. The principle is the same: cheaper, more precise checks first.
- **Unit tests belong to the people who write the code.** In this sample, the application is not ours, so our suites sit at the API, UI, hybrid, accessibility and visual levels. In a real team, QE would help developers with unit-test design and review.
- **Hybrid tests couple to implementation details.** Seeding a cart through the API depends on how the app stores it. We keep at least one fully UI-driven test as a safety net.
- **Contract tests** can replace some end-to-end checks between services. They are planned in the [API and contract testing suite](https://github.com/DenishaNPatel/quality-engineering-playbook).

## State of the sample suite

Counts from the Playwright framework repository, generated with `npx playwright test --list`:

| Level | Tests | Folder |
|---|---|---|
| Smoke and framework | 3 | `tests/smoke` |
| API | 5 | `tests/api` |
| UI | 3 | `tests/ui` |
| Hybrid | 2 | `tests/hybrid` |
| Accessibility | 1 | `tests/a11y` |
| Visual | 1 | `tests/visual` |

The shape is checked, not assumed: With only 15 tests total, the API (5) and UI (3) counts are far too close, turning the test pyramid into a brittle diamond where slow browser checks nearly match fast backend validation..