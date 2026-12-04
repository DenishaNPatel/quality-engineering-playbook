# Code Review Checklist for Test Code

**Status:** Draft v1 · **Last reviewed:** 12/04/2026

Test code gets the same review as production code, because a weak test is worse than no test: it gives false confidence. This checklist supports the [test code standards](../02-automation/test-code-standards.md). It is for reviewers and for authors checking their own work before asking for a review.

## How to use it

- **Authors:** run through it before opening the pull request. Most comments disappear.
- **Reviewers:** you do not need every box on every pull request. Start with the first section, because a test at the wrong level is the most expensive mistake.
- **Do not review style by hand.** Let a linter and formatter do that, so humans spend time on design and risk.

## 1. Is this the right test?

- [ ] The test has a clear purpose. I can say in one sentence what bug it would catch.
- [ ] It sits at the right level (see [test pyramid decisions](../01-test-strategy/test-pyramid.md)). A rule that an API test can check is not tested through the browser.
- [ ] It does not duplicate coverage that already exists lower down.
- [ ] It protects something that matters, according to the [risk matrix](../01-test-strategy/risk-matrix.md), or the pull request explains why it is worth keeping.

## 2. Is it readable?

- [ ] The name describes the behaviour (`wrong password shows an error`), not the mechanics (`test2`).
- [ ] It tests **one behaviour**. If the name needs "and", it may be two tests.
- [ ] Arrange, act, and assert are easy to tell apart.
- [ ] Long UI flows use `test.step` (or the equivalent) so failures point to a stage.
- [ ] No comment explains what the code does. Comments explain **why**.

## 3. Is it independent and repeatable?

- [ ] The test runs alone, in any order, and in parallel.
- [ ] It creates its own data through builders or the API, and does not rely on records left by another test.
- [ ] Generated data is unique per run (for example a unique email).
- [ ] It cleans up after itself, or the data is safe to leave behind.
- [ ] It does not change shared seeded accounts.

## 4. Is it reliable?

- [ ] No fixed sleeps or arbitrary waits. Waiting is for a specific condition.
- [ ] Locators use role, accessible name, or test ID. No position-based or long CSS chains. Any exception has a comment.
- [ ] Assertions wait automatically (web-first), or the explicit wait is for a real condition.
- [ ] No reliance on animation, timing, or network speed.
- [ ] No hidden environment assumptions (a specific browser size, locale, time zone, or machine).

## 5. Is the assertion meaningful?

- [ ] It asserts what a user or caller would notice, not an implementation detail.
- [ ] A failing assertion would explain itself. Where it would not, it carries a message.
- [ ] The test **can** fail. A quick check: temporarily break the behaviour and confirm the test goes red. A test that cannot fail is decoration.
- [ ] No assertion that always passes (for example, checking the count is greater than or equal to zero).

## 6. Is it maintainable?

- [ ] Locators and actions live in page objects or components, not copied into tests.
- [ ] Assertions stay in the test, not hidden inside page objects, so a reader sees what is verified.
- [ ] Shared setup belongs in a fixture or helper. Copy-pasted setup is a defect.
- [ ] No large "utilities" dumping ground. Helpers are small and single-purpose.
- [ ] A change in the UI would require editing **one** place.

## 7. Is it safe?

- [ ] No credentials, tokens, or personal data in the code or in test output.
- [ ] Secrets come from environment variables or CI secrets.
- [ ] Attached artifacts (traces, screenshots, logs) do not expose sensitive values.
- [ ] New dependencies are justified, maintained, and reasonably small.

## 8. What does it cost the pipeline?

- [ ] The expected extra runtime is acceptable.
- [ ] It does not add a slow test to the quick feedback tier without reason.
- [ ] Tags and projects are correct (`@smoke`, `@api`, and so on), so it runs where intended.
- [ ] If it is flaky, it is **not** merged with a retry as the fix (see the [flaky test policy](../02-automation/flaky-test-policy.md)).

## 9. Is the pull request itself healthy?

- [ ] It is small enough to review in a sitting. Over a few hundred changed lines, ask to split it.
- [ ] The description says what changed and why, and how it was verified.
- [ ] The author ran the tests locally, and CI is green.
- [ ] The [definition of done](../04-templates/definition-of-done.md) items that apply are ticked.

## Selenium and Java notes

The same ideas apply in other stacks. Specific things to check:

- [ ] Explicit waits (`WebDriverWait`) are used, with no `Thread.sleep()` and no long implicit waits.
- [ ] The driver is created and quit per test in a thread-safe way, with no `static WebDriver` shared across parallel tests.
- [ ] No `WebElement` instances stored across page loads (stale element risk). Locate again, or store the `By`.
- [ ] Assertions use the test framework's assertion API with failure messages.

## Giving good feedback

A review is a conversation about the code, never about the person.

| Do | Avoid |
|---|---|
| Ask a question when you are not sure ("What happens if the cart is empty?") | Assuming the author is wrong |
| Say **why**, not only what ("This sleeps for 3 seconds, which hides a timing problem") | "This is bad" |
| Offer a concrete suggestion or snippet | Leaving a problem without a direction |
| Praise what is good, specifically | Only listing problems |
| Mark the weight of each comment | Making every comment sound equally urgent |

A simple labelling convention keeps reviews fast and friendly:

| Label | Meaning |
|---|---|
| **blocking:** | Must change before merge |
| **suggestion:** | Worth considering; author decides |
| **question:** | I need to understand; no change implied |
| **nit:** | Tiny, optional, never blocks |
| **praise:** | This is good, keep doing it |

Examples:

> **blocking:** This test creates its user through the registration page. Please use the `registeredUser` fixture, so a registration bug does not break unrelated tests.

> **question:** Is the 5-second wait here covering a known race? If so, can we wait for the response instead?

> **praise:** Nice use of the builder here. The test reads like a sentence now.

## Review etiquette

- **Respond within one working day.** A waiting pull request blocks someone.
- **Review the test, then the page object, then the data.** That order follows the reader's path.
- **Run it.** For anything non-trivial, check out the branch and run the test. Reading is not enough.
- **Approve when it is good enough, not when it matches how you would write it.** Style differences are not defects.
- **Authors:** reply to every comment, even if only "done." Resolve conversations when settled.
- **Disagree in a call, not in a thread**, if a discussion goes round twice.

## Common review comments

| Before | After | Why |
|---|---|---|
| `await page.waitForTimeout(3000)` | `await expect(locator).toBeVisible()` | Waits for the condition, not a guess |
| `page.locator('div > div:nth-child(3) button')` | `page.getByRole('button', { name: 'Place order' })` | Survives layout changes |
| Registers a user through the UI in every test | `registeredUser` fixture via the API | Faster and independent |
| One test with five unrelated assertions | Five small tests | A failure names the broken behaviour |
| Assertion inside the page object | Assertion in the test | The reader sees what is checked |
| `expect(items.length).toBeGreaterThan(-1)` | `expect(items.length).toBeGreaterThan(0)` | The first can never fail |

## Honest limits

- A checklist cannot replace judgement. If every box ticks and something still feels wrong, trust the feeling and ask a question.
- Too many mandatory items makes people tick without looking. Keep the list current and short, and remove items that never catch anything.
- Review quality depends on the team's culture more than any document.