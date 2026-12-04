# Quality Metrics

**Status:** Draft v1 · **Last reviewed:** 12/04/2026

A metric is only useful if it changes a decision. This document defines a small set of quality metrics, how to collect them, and how they get misused. Examples refer to the sample product (Toolshop) and its Playwright framework. All sample numbers are illustrative, not measurements.

## Principles

1. **Measure outcomes, not activity.** "Bugs reaching customers" says more than "test cases written."
2. **Every metric has a question and an owner.** If no decision depends on it, stop collecting it.
3. **Trends beat snapshots.** One number means little. A direction over several weeks means something.
4. **Pair metrics that can be gamed.** Speed with stability, coverage with escaped defects.
5. **Metrics describe the system, not individuals.** The moment they rank people, people optimise the number instead of quality.
6. **Define it precisely.** "Flaky rate" means nothing until you say what is counted and over what period.

## The core set

### 1. Escaped defects

| | |
|---|---|
| **Question** | Are we finding problems before customers do? |
| **Definition** | Defects found in production, per release or per month. Optionally as a share: escaped ÷ (escaped + found before release). |
| **Source** | Issue tracker, with a field marking where each defect was found |
| **Review** | Every release, trend monthly |
| **Watch out for** | Severity: one critical escape outweighs ten cosmetic ones. Report by severity. Also, a falling number can mean customers stopped reporting, not that quality improved. |
| **Measurable for the sample project?** | No: there is no production. |

### 2. Time to feedback

| | |
|---|---|
| **Question** | How long does a developer wait to learn whether a change is safe? |
| **Definition** | Duration of the pull-request pipeline, from push to final result. Report the median and the slowest 10 percent (p90), because averages hide the painful runs. |
| **Source** | CI run durations |
| **Review** | Weekly |
| **Watch out for** | Speeding up by deleting valuable tests. Pair it with escaped defects. |
| **Sample** | not measured |

### 3. Flaky rate

| | |
|---|---|
| **Question** | Can we trust a red build? |
| **Definition** | Test executions that failed and then passed on retry ÷ total test executions, per week. Also track the number of distinct tests that flaked. |
| **Source** | Test reports that mark retried passes as *flaky* (Playwright does this) |
| **Review** | Weekly |
| **Watch out for** | Raising retries lowers visible failures but hides flakiness. Always count retried passes. Target and action thresholds are team decisions, covered in the [flaky test policy](../02-automation/flaky-test-policy.md). |
| **Sample** | none observed |

### 4. False failure rate

| | |
|---|---|
| **Question** | When the build is red, is something actually wrong? |
| **Definition** | Red builds not caused by a real product defect (environment, test bug, flake) ÷ all red builds. |
| **Source** | Triage notes when a build is investigated: tag each red build with a cause |
| **Review** | Monthly |
| **Watch out for** | Needs honest triage. If failures are not classified, the number is meaningless. |

### 5. Time to detect and time to fix

| | |
|---|---|
| **Question** | How long do problems live? |
| **Definition** | *Time to detect:* from the change that introduced a defect to its discovery. *Time to fix:* from discovery to a released fix. Report medians by severity. |
| **Source** | Issue tracker plus version control history |
| **Review** | Monthly |
| **Watch out for** | Measuring introduction time takes effort, so many teams measure only from report to fix. Say which you use. |
| **Measurable for the sample project?** | Only partly, through your own issue log. |

### 6. Risk coverage

| | |
|---|---|
| **Question** | Are we testing the things that matter most? |
| **Definition** | Share of Critical and High risks in the [risk matrix](../01-test-strategy/risk-matrix.md) that have the test levels the matrix requires. |
| **Source** | The "coverage today" column of the risk matrix, kept up to date |
| **Review** | Every release, and whenever the matrix changes |
| **Watch out for** | A box ticked on paper is not the same as a good test. Review quality, not only existence. |
| **Sample** | 3 of 5 Critical/High risks fully covered |

This is the most useful metric on the list, because it ties testing effort straight to risk. It also costs nothing to collect.

### 7. Suite health

| | |
|---|---|
| **Question** | Is the test suite getting easier or harder to live with? |
| **Definition** | Full-suite runtime, the slowest 10 tests, number of quarantined tests, and the age of the oldest quarantined test. |
| **Source** | CI reports and the `@quarantine` tag |
| **Review** | Weekly |
| **Watch out for** | A growing quarantine list is a warning sign even if everything else looks green. |

## Metrics I avoid, and why

| Metric | Why it misleads |
|---|---|
| **Number of test cases** | Rewards quantity. A thousand redundant tests are worse than fifty good ones. |
| **Automation percentage** ("80 percent automated") | Says nothing about value. You can automate the wrong things completely. |
| **Code coverage as a target** | Once it is a target, people write tests that execute code without checking anything. Useful as a hint about untested areas, harmful as a goal. |
| **Pass rate on its own** | A 100 percent pass rate may mean the tests are healthy or too weak to fail. |
| **Bugs found per tester** | Punishes people for working on stable features and rewards filing trivial reports. |
| **Escaped defects per developer** | Turns a team measure into blame, so people hide defects. |
| **Defect counts without severity** | Ten typos and one data-loss bug are not "eleven defects." |

A pattern worth naming: once a measure becomes a target, it stops being a good measure. Choose metrics you are willing to see move for good or bad reasons, and read them together.

## Pairs that keep each other honest

| If you track | Also track | Because |
|---|---|---|
| Time to feedback | Escaped defects | Speed gained by dropping coverage shows up as escapes |
| Flaky rate | Quarantine count | Quarantine can hide flakiness instead of fixing it |
| Code coverage | Risk coverage | Coverage of the wrong code is not protection |
| Pass rate | Flaky rate | A high pass rate with many retries is a false comfort |

## Collecting the numbers from the sample project

The Playwright framework can produce most inputs without extra tools.

**Flaky and total counts.** Playwright's JSON reporter includes a summary block. Run the suite with the JSON reporter writing to a file:

```bash
PLAYWRIGHT_JSON_OUTPUT_NAME=results.json npx playwright test --reporter=json
node -e "console.log(require('./results.json').stats)"
```

PowerShell:

```powershell
$env:PLAYWRIGHT_JSON_OUTPUT_NAME="results.json"
npx playwright test --reporter=json
node -e "console.log(require('./results.json').stats)"
```

The `stats` object reports counts of expected, unexpected, flaky and skipped tests plus total duration. Check the reporter's current documentation if a field name differs from what you see.

**Pipeline duration.** Each GitHub Actions run shows its total time on the run page. Note a handful of recent runs, take the median, and note the slowest.

**Quarantine count.** Count the tests carrying the tag:

```bash
grep -rn "@quarantine" tests | wc -l
```

PowerShell: `(Select-String -Path tests -Pattern "@quarantine" -Recurse).Count`.

For a real product, add the issue tracker (escaped defects, fix times) and a dashboard. Most teams start with a simple spreadsheet and weekly review, and that is enough.

## How the numbers get used

**Weekly (team, 15 minutes):** look at time to feedback, flaky rate, quarantine count, and slowest tests. Decide on one action, such as fixing the three flakiest tests.

**Per release (with the product owner):** use the release readiness summary below.

**Quarterly:** re-score the risk matrix, look at trends, and retire any metric nobody used.

### Release readiness summary (template)

```markdown
## Release <version> readiness: 12/04/2026

**Recommendation:** ship / ship with known risks / hold

**What was tested:** (areas and levels, linked to the risk matrix)
**What was not tested, and why:**
**Results:** pass/fail on target browsers, accessibility scan, flaky tests this cycle
**Open defects:** (critical and high only, with owners)
**Risks accepted:** (what, by whom)
**Since last release:** escaped defects <n>, time to feedback <median>
```

It is a conversation tool, not a gate that QE alone controls. The product owner decides what risk to accept, and QE makes sure the choice is informed.

## Baseline for the sample project

| Metric | Value | Date measured |
|---|---|---|
| Total automated tests | 15 | 12/04/2026 |
| Flaky tests in the last CI run | <fill in> | 12/04/2026 |
| Pipeline duration (median of recent runs) | not measured | 12/04/2026 |
| Quarantined tests | 2 | 12/04/2026 |
| Critical/High risks with required coverage | 4 | 12/04/2026 |

Use "not measured" where you don't have a number. That is better than a guess.

## Limits of this document

- Thresholds depend on the team and product, so the document offers no universal targets.
- Metrics can't capture everything that matters. Listening to developers and customers still beats a dashboard.
- Collecting data has a cost. Start with two or three metrics and add more only when a decision needs them.