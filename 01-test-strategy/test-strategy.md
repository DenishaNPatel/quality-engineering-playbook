# Test Strategy: Toolshop (sample product)

**Status:** Draft v1 · **Owner:** Denisha Patel · **Last reviewed:** 12/04/2026

This strategy covers the Toolshop practice application, an online store with a web UI and a REST API. It exists to show how I would set up quality work on a new product: what we protect, how we test it, and where we knowingly accept risk. Requirements and numbers are illustrative unless stated.

## 1. Purpose and scope

**Purpose:** give the team a shared answer to "how do we know this is good enough to release?"

| In scope | Out of scope |
|---|---|
| Storefront: browse, search, product detail | Hosting and infrastructure of the practice app |
| Accounts: registration, login, profile | Third-party payment provider internals |
| Cart and checkout | Native mobile apps (none exist) |
| REST API behind the UI | Penetration testing (see section 6) |
| Cross-browser behaviour (Chromium, Firefox, WebKit) | Load testing at production scale |
| Accessibility basics | |

## 2. Product context and assumptions

What we know: Toolshop is an Angular web app on a REST API with Swagger documentation, a seedable database, and `data-test` attributes on UI elements. Its authors also publish a version with deliberately planted bugs.

Assumptions this strategy relies on (to be confirmed with the product owner in a real project):

- Revenue depends on completing checkout, so checkout and payment are the highest-value flows.
- Customer accounts hold personal data (address, phone, date of birth).
- Releases are frequent, so feedback speed matters.
- The team can change the product, so testability requests (stable test IDs, seedable data) are realistic.

## 3. Quality goals

What "good" means here, in order of importance:

1. **A customer can find a product, pay, and get confirmation.** Nothing outranks this.
2. **Customer data is protected.** Authentication and authorization failures are release blockers.
3. **The product works in the browsers our customers use.**
4. **The product is usable by people with disabilities.** Not a legal claim; a goal we check automatically and manually.
5. **Changes ship without fear.** The test suite gives fast, trustworthy feedback.

## 4. Risk-based focus

Effort follows risk, not feature count. The detailed ranking lives in the [risk matrix](risk-matrix.md). In summary:

| Area | Risk | Depth of testing |
|---|---|---|
| Checkout and payment | High impact, medium likelihood | Deep: unit, API, UI, exploratory |
| Authentication and account data | High impact, medium likelihood | Deep: API-heavy, plus security checks |
| Product search and listing | Medium impact, high change rate | Moderate: API plus a few UI checks |
| Registration and profile | Medium impact, medium likelihood | Moderate: API data-driven, one UI path |
| Static and informational pages | Low impact | Light: smoke only |

## 5. Test levels and ownership

| Level | What it checks | Who writes it | When it runs |
|---|---|---|---|
| Unit | Business rules, validation, calculations | Developers | Every commit |
| API / integration | Endpoints, validation, auth, error handling, contracts | Developers and QE together | Every pull request |
| UI end-to-end | Critical user journeys only | QE, with developer review | Every pull request (smoke tier), nightly (full) |
| Visual | Stable components, not whole pages | QE | Every pull request |
| Accessibility | Automated rule checks on key pages | QE | Every pull request |
| Exploratory | New features and risky changes | QE and developers | Per feature, time-boxed |

Principle: **if a lower level can catch it, a higher level does not repeat it.** Detail in [test pyramid decisions](test-pyramid.md).

## 6. Test types and approach

- **Functional:** API tests for rules and validation, a thin UI layer for journeys. Registration is tested across countries with matching address formats.
- **Cross-browser:** UI journeys run on Chromium, Firefox and WebKit. API, accessibility and visual checks run on Chromium only, since results do not vary by browser.
- **Accessibility:** automated scans fail the build on critical and serious issues. Automation covers only part of what matters, so a manual review with a keyboard and a screen reader happens for new pages.
- **Visual regression:** component-level only. Full-page comparisons break on data changes and cost more than they return.
- **Performance:** a small API load check with agreed thresholds in CI. Production-scale load testing is out of scope.
- **Security:** authentication and authorization checks at API level (access without a token, access to another user's data), plus dependency scanning. Penetration testing is a separate engagement and out of scope.
- **Exploratory:** each feature gets a charter and a time box. See the [exploratory charter template](../04-templates/exploratory-charter.md).
- **Not automated, by choice:** one-off layout polish, copy review, and anything whose automation cost exceeds its value. See [what to automate](../02-automation/what-to-automate.md).

## 7. Environments and test data

| Environment | Purpose | Data |
|---|---|---|
| Local | Development and debugging | Seeded database, resettable in one command |
| CI | Automated checks on every change | Freshly seeded each run |
| Shared practice site | Hosted target when local is unavailable | Shared and unpredictable: read-mostly tests only |

Test data rules:

- Tests create their own data through the API and never depend on records created by other tests.
- Generated users are unique per run.
- Seeded demo accounts are used only for login, never modified.
- No real personal data anywhere.

## 8. Entry and exit criteria

**Ready to test a change (entry):**
- Acceptance criteria are written and understood.
- The change builds and passes unit tests.
- Test data and environment are available.

**Ready to merge (pull request exit):**
- Smoke tier and affected-area tests pass.
- No new critical or serious accessibility violations.
- No unexplained flaky failures.

**Ready to release (release exit):**
- Full suite passes on all target browsers.
- No open defects in checkout, payment, or authentication.
- Known gaps are listed and accepted by the product owner (section 11).
- Rollback plan is understood.

## 9. Tooling

| Need | Choice | Why |
|---|---|---|
| UI and API automation | Playwright with TypeScript | Reliable auto-waiting, API and UI in one tool, built-in traces |
| Alternative UI stack | Selenium with Java | Common in enterprise teams, so shown in a second framework |
| Accessibility | axe-core | Standard rule set, integrates with Playwright |
| Reporting | Playwright HTML report, optionally Allure | Failure evidence in one place |
| CI | GitHub Actions | Matrix and sharding without extra infrastructure |

Tools are chosen for the team's skills and the product's needs. The strategy would still hold if the tools changed.

## 10. Reporting and communication

- Every pull request shows pass/fail and failure evidence (trace, screenshot).
- Release readiness is a short written summary: what was tested, what was not, open risks. See [quality metrics](../03-metrics/quality-metrics.md).
- Failures are triaged the same day. A red build is never left for someone else.

## 11. Known gaps and accepted risks

Listed deliberately, so the team decides knowingly:

| Gap | Why accepted | Revisit when |
|---|---|---|
| No production-scale load testing | Practice app, no real traffic | Real traffic or a launch is planned |
| No penetration testing | Out of scope for this exercise | Before handling real payments |
| Browser coverage limited to three engines | Matches the assumed customer base | Analytics show other browsers matter |
| Manual accessibility review is partial | Limited time | A page is added or redesigned |

## 12. Lessons from practice

**[Environment and Test Data Collision]**
- **What happened:** [Multiple QA engineers and automated pipelines shared a single staging environment, causing tests to fail unpredictably when one run mutated or deleted the test data another run was actively using.]
- **What I changed:** [We containerized our test dependencies so each automated run spins up an isolated database seeded with synthetic, self-contained data via API calls, tearing it down once the suite finishes. Making tests generate their own isolated state eliminated 90% of our environment-related debugging, and we would make this our default architecture.]
- **What I'd do again, or differently:** [Differently, we would invest in a standardized data-factory library earlier so writing setup scripts doesn't become repetitive boilerplate.]  

## 13. Review

This strategy is reviewed when the product's risk profile changes (new payment method, new market), after a serious production defect, and at least every quarter. Changes are made by pull request, like code.