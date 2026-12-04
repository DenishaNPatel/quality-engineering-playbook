# Bug Report Template

**Status:** Draft v1 · **Last reviewed:** 12/04/2026

A good bug report lets a developer reproduce the problem without asking a single question. Copy the template below, delete the guidance, and fill it in.

## Before you file

- **Reproduce it at least twice.** A bug seen once is a note, not a report.
- **Search first.** Someone may have filed it already.
- **One problem per report.** Two problems can't be fixed, closed, or prioritised separately if they share a ticket.
- **Minimise the steps.** Remove every step that is not needed to trigger the problem.

## Template

```markdown
**Title:** [what is wrong] in [where], when [condition]

**Environment**
- Build/version: [commit, release, or URL]
- Browser/OS/device: [e.g. Firefox, Windows 11]
- Test data: [account used, products involved]

**Severity:** [Critical / High / Medium / Low]
**Frequency:** [always / n of m attempts / only under condition]

**Steps to reproduce**
1. [Start state, e.g. logged in as the seeded customer]
2. [Action]
3. [Action]

**Expected result**
[What should happen, and why you believe so (requirement, spec, or earlier behaviour)]

**Actual result**
[What happens instead, including exact error text]

**Evidence**
[Screenshot, video, trace, HAR file, API request and response, console output]

**Workaround**
[A way to avoid the problem, or "none known"]

**Notes**
[Suspected cause, related defects, when it started, what you already ruled out]
```

## Writing the title

A title is read far more often than the body. Make it say what is wrong and where.

| Weak | Strong |
|---|---|
| Checkout broken | Order total shows 0.00 on checkout when a discounted item is added twice |
| Login issue | Login with a valid password returns 500 when the email contains a plus sign |
| Search not working | Searching for a product name with an apostrophe returns an empty list |

## Severity: how bad is the effect?

Severity describes the **impact**. Priority (how soon to fix it) is the product owner's call, because it also depends on cost, deadlines, and other work.

| Severity | Meaning | Example |
|---|---|---|
| **Critical** | Data loss, security breach, money affected, or a core journey cannot be completed with no workaround | Customers are charged the wrong amount |
| **High** | A major function fails or is badly wrong, but a workaround exists | Search fails, but browsing by category works |
| **Medium** | A function misbehaves in a limited way | A filter ignores one option |
| **Low** | Cosmetic or minor, with little effect on the task | Misaligned label |

## Evidence checklist

| Type of problem | Attach |
|---|---|
| Visual | Screenshot with the problem marked, plus browser and window size |
| Flow | Short screen recording, or a Playwright trace |
| API | Full request and response, with any secrets removed |
| Intermittent | How often it happened, over how many attempts, and when it started |
| Console error | Exact text and the network request that failed |

Never include real personal data, passwords, or tokens. Redact before attaching.

## Fictional example (for illustration only)

```markdown
**Title:** Cart quantity resets to 1 after changing quantity and refreshing, when logged in

**Environment**
- Build: example-build-123
- Browser/OS: Chromium on Windows 11
- Test data: seeded customer account, any product

**Severity:** Medium
**Frequency:** Always (5 of 5 attempts)

**Steps to reproduce**
1. Log in as the seeded customer.
2. Add any product to the cart.
3. Change the quantity to 3.
4. Refresh the page.

**Expected result**
Quantity is still 3, because the cart is saved for logged-in users.

**Actual result**
Quantity shows 1, and the cart total changes accordingly.

**Evidence**
Screen recording attached.

**Workaround**
Change the quantity again after refreshing.

**Notes**
Quantity is correct in the API response; suspect the page reads the wrong field after reload.
```

This example is invented to show the format. It is not a real defect.

## After filing

- Answer questions quickly, because a stale report loses context.
- Retest the fix and note the build you verified it on.
- If it escaped to production, ask what let it through (a test gap, a missing requirement, or a deliberate risk), and record the answer for the [quality metrics](../03-metrics/quality-metrics.md).