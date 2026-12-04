# Flaky Test Policy

**Status:** Draft v1 · **Last reviewed:** 12/04/2026

A flaky test passes and fails without any change to the code. Flaky tests teach people to ignore red builds, and then real failures hide among false ones. This policy defines how we find, handle, and remove them. The examples use the Playwright framework from the sample project.

## Principles

1. **A flaky test is a bug in the suite.** It is fixed or removed, never tolerated.
2. **Retries are for detection, not for hiding.** A retried pass is reported as flaky and counted.
3. **Visibility beats silence.** Quarantined tests are listed, owned, and have a deadline.
4. **Trust is the asset.** A red build must always mean something.

## 1. Detect

- CI retries a failed test up to twice. A test that fails and then passes is reported as **flaky** in the results, not as a clean pass.
- Retries are off locally, so developers see real failures immediately.
- Every CI run records the number of flaky tests. The count and trend are reviewed weekly (see [quality metrics](../03-metrics/quality-metrics.md)).

Retries can hide a problem when nobody looks at the flaky count. The retry setting is only acceptable because the count is reviewed.

## 2. Investigate

Reproduce before changing anything:

```bash
npx playwright test tests/ui/home.spec.ts --repeat-each=20 --retries=0
```

If it fails at least once in twenty runs, you have a reproducible case. Then read the trace of a failing run (`npx playwright show-trace`) to see what the page and network looked like at the moment of failure. Next, find the cause in this table:

| Cause | Typical signs | Typical fix |
|---|---|---|
| **Timing** | Fails on a slow machine or CI, passes locally | Wait for a real condition with web-first assertions, never a fixed sleep |
| **Shared test data** | Passes alone, fails alongside other tests | Each test creates its own data and cleans up |
| **Order dependence** | Passes in one order, fails in another | Make tests independent; run in random order to prove it |
| **Parallelism** | Fails only with several workers | Remove shared state; use unique data per worker |
| **Environment** | Fails when the app or network is slow or restarting | Health check before the run; fix the environment, not the test |
| **Third-party dependency** | Fails when an external service is slow or down | Stub it; test only our side |
| **Real race condition in the product** | Fails rarely, reproduces under load | **This is a product bug.** Report it; do not mask it |

The last row matters most. A flaky test is sometimes the first sign of a real defect. Never assume the test is at fault without checking.

## 3. Fix

Patterns that remove most flakiness:

- Use **web-first assertions** that wait automatically (`await expect(locator).toBeVisible()`), and avoid `waitForTimeout` and fixed sleeps.
- Locate elements by **role or test ID**, not by brittle CSS paths or position.
- Create test data **through the API** with unique values, and never reuse records between tests.
- Keep each test **independent**: no test relies on another having run first.
- Wait for the **specific condition** you need (a response, an element state), not "a while."

## 4. Quarantine

If a test cannot be fixed within a day or two:

1. Tag it `@quarantine` and add an issue annotation with an owner and a link:

   ```ts
   test(
     'applies a discount code',
     { tag: '@quarantine', annotation: { type: 'issue', description: 'QE-123 flaky on WebKit, owner: Denisha' } },
     async ({ page }) => { /* ... */ },
   );
   ```

2. Quarantined tests are skipped by default. Run them deliberately with:

   ```bash
   RUN_QUARANTINE=1 npx playwright test
   ```

3. Every quarantined test needs an **owner**, an **issue**, and a **deadline of 14 days**.
4. The quarantine list is shown in the team's weekly review. It is never allowed to grow quietly.

Quarantine is a waiting room, not a graveyard.

## 5. Fix or delete

When the deadline passes, the owner decides:

| Situation | Decision |
|---|---|
| Cause found and fixed | Remove the tag, watch for a week |
| Cause cannot be found, area is high risk | Rewrite the test differently, possibly at a lower level |
| Cause cannot be found, area is low risk | **Delete the test** and note the gap in the strategy |

Deleting a flaky test is a legitimate decision. Leaving it in permanent quarantine is not.

## Guardrails

| Rule | Why |
|---|---|
| No `sleep` or fixed-time waits | They convert timing problems into slower timing problems |
| No blanket retry increases to "fix" flakiness | Raising retries hides the signal |
| No new tests added to a suite whose flaky rate is above the agreed limit | Fix the foundation first |
| A flaky failure is never ignored by merging past it | A red build is investigated the same day |

The agreed limit is a team decision. A common starting point is to treat anything above about 1 to 2 percent of runs as a problem. The right number depends on the team, and it is a judgement call, not a standard.

## Who does what

| Role | Responsibility |
|---|---|
| Author of the test | First to investigate when it flakes |
| Quality engineer | Maintains this policy, reviews the weekly flaky count, helps find root causes |
| Developers | Fix product-side races and slow endpoints |
| Whole team | Treat a red build as everyone's problem |

## Honest limits

- Some flakiness comes from infrastructure that nobody on the team controls. Document it instead of pretending it is solved.
- Repeating a test 20 times does not prove it is stable. It shows failures that happen often enough to catch.
- A policy only works if it is followed on busy weeks too.