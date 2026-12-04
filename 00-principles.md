# Quality Principles

Ten principles I use to decide what to test, how to test it, and when to stop. Each one has a concrete example from the sample product, Toolshop (an online store).

## 1. Quality is a team outcome; QE is an enabler

Developers write tests, product owners define acceptance criteria, and quality engineers make all of that effective. If quality only exists in the QA column, it arrives late and costs more.

*In practice:* a pull request that changes checkout includes its own tests. QE reviews the test design and fills the gaps, rather than testing it afterwards.

## 2. Test at the lowest level that gives the confidence

A bug that a unit or API test can catch should not need a browser test. Browser tests are slow and fragile, so they are reserved for what only a browser can show.

*In practice:* invalid postal codes are checked by an API test across many countries. The UI gets one test proving the error is displayed.

## 3. Fast feedback beats exhaustive coverage

A 5-minute suite that runs on every pull request protects more than a 3-hour suite that runs nightly. Developers stop trusting feedback that arrives after they have moved on.

*In practice:* a small smoke tier gates every merge. The wider suite runs in parallel, and the slowest tests are measured and reviewed.

## 4. Risk decides the effort, not coverage numbers

Payment and account security get deep testing. A footer link gets a glance. A coverage percentage says how much code ran, not how much risk was reduced.

*In practice:* checkout and login are tested at several levels. The "About" page has one smoke check.

## 5. A flaky test is a bug in the suite

A test that fails at random teaches people to ignore red builds, and then real failures hide among the false ones. Retrying until green hides the problem instead of fixing it.

*In practice:* flaky tests are quarantined with an owner and a deadline, then fixed or deleted. See the flaky test policy.

## 6. Automate repeatable checks; keep humans for discovery

Automation confirms what we already know. Exploratory testing finds what nobody thought to check. Neither replaces the other.

*In practice:* regression checks are automated. Each new feature also gets a time-boxed exploratory session with a written charter.

## 7. Tests are production code

Tests get code review, clear naming, small functions, and refactoring. A messy test suite is expensive to maintain and gets abandoned.

*In practice:* page objects are reviewed like any other code, and duplicated locators are treated as a defect.

## 8. Measure outcomes, not activity

The number of test cases says little. Bugs that escape to production, time to detect and fix them, and how often the suite gives false alarms say a lot.

*In practice:* we track escaped defects and flaky rate, not "tests written this sprint."

## 9. Testability is a feature

If a product is hard to test, it is also hard to change safely. Stable test IDs, controllable test data, and API access are requests QE makes of the product, early.

*In practice:* Toolshop exposes `data-test` attributes and a seedable database, which is why its tests can be fast and stable.

## 10. Be honest about what is not tested

Every test strategy leaves gaps. Writing them down lets the team accept the risk knowingly instead of discovering it in production.

*In practice:* each release notes the areas with thin coverage, and who accepted that risk.