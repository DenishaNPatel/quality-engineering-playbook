# Risk Matrix: Toolshop (sample product)

**Status:** Draft v1 · **Last reviewed:** 12/04/2026

Risk decides how much testing an area gets. This document ranks the risks for the sample product and states what each one earns in test effort. All scores are illustrative judgments for a practice application, not measured data.

## How scoring works

**Score = Likelihood × Impact.**

| Score | Likelihood (how likely is it to go wrong?) | Impact (how bad is it if it does?) |
|---|---|---|
| 1 | Rare: stable, simple, rarely changed | Cosmetic: nobody is blocked |
| 2 | Unlikely | Annoying: workaround exists |
| 3 | Possible: moderate complexity or change | Painful: a task fails for some users |
| 4 | Likely: complex or changes often | Serious: money, trust, or many users affected |
| 5 | Almost certain: known fragile area | Severe: money lost, data exposed, or legal trouble |

| Band | Score | Testing response |
|---|---|---|
| **Critical** | 15 and above | Tested at three or more levels, plus exploratory sessions. A failure blocks release. |
| **High** | 10 to 14 | API-level coverage plus at least one UI check, reviewed on every change. |
| **Medium** | 5 to 9 | One well-chosen automated check, or lighter API coverage. |
| **Low** | 4 and below | Smoke check only, or none. |

## Risk register

| ID | Risk | Likelihood | Impact | Score | Band |
|---|---|---|---|---|---|
| R1 | Checkout or payment calculates or charges the wrong amount | 3 | 5 | 15 | Critical |
| R2 | Broken authorization: a user sees another user's data or reaches admin functions | 3 | 5 | 15 | Critical |
| R3 | Payment succeeds but the order or confirmation is not recorded | 2 | 5 | 10 | High |
| R4 | Login or session handling fails (valid users locked out, sessions that never expire) | 3 | 4 | 12 | High |
| R5 | Personal data exposed in API responses | 2 | 5 | 10 | High |
| R6 | Wrong price or discount displayed | 2 | 4 | 8 | Medium |
| R7 | Cart loses items or shows the wrong quantity | 3 | 3 | 9 | Medium |
| R8 | Registration validation wrong: valid input rejected or invalid input accepted | 3 | 3 | 9 | Medium |
| R9 | Search returns wrong or empty results | 4 | 2 | 8 | Medium |
| R10 | Layout or behaviour breaks in one browser engine | 3 | 3 | 9 | Medium |
| R11 | Accessibility blockers (keyboard traps, unlabeled inputs) | 3 | 3 | 9 | Medium |
| R12 | Product listing becomes slow under load | 2 | 3 | 6 | Medium |
| R13 | Informational pages broken | 2 | 1 | 2 | Low |

### Why these scores

- **R1 and R2 are Critical.** Money and other people's data are the two things users cannot forgive losing. Both are assumed to be changed regularly, so likelihood is 3.
- **R9 has the highest likelihood but a low impact (2).** Search changes often, but customers can still browse by category, so it earns moderate effort and not deep effort.
- **R5 and R3 score lower on likelihood** because they involve code that rarely changes, but their impact is so large that they stay High.
- **R11 is rated 3 on both axes as an assumption.** Accessibility problems are common in web apps, and the impact on affected users is real.

## Heat map

| Impact ↓ / Likelihood → | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| **5** | | R3, R5 | **R1, R2** | | |
| **4** | | R6 | R4 | | |
| **3** | | R12 | R7, R8, R10, R11 | | |
| **2** | | | | R9 | |
| **1** | | R13 | | | |

## Test response by risk

| ID | Test levels | Exploratory | Coverage in the Playwright repo today |
|---|---|---|---|
| R1 | Unit (totals), API (cart and payment rules), UI (one full purchase) | Yes, every release | partial |
| R2 | API (access with no token, access to another user's resources, non-admin calling admin endpoints), UI (one) | Yes | none |
| R3 | API (order exists after payment), UI (confirmation page) | Yes | none |
| R4 | API (login success and failure), UI (login and wrong password) | Light | full |
| R5 | API (response schema excludes sensitive fields) | No | full |
| R6 | API (price data), UI (one product page) | No | partial |
| R7 | API (cart operations), hybrid (API-built cart shown in UI) | Light | full |
| R8 | API (data-driven by country), UI (one error display) | No | full |
| R9 | API (search endpoint), UI (search narrows results) | No | full |
| R10 | UI journeys on Chromium, Firefox, WebKit | No | full |
| R11 | Automated axe scans, manual keyboard review for new pages | Yes, for new pages | partial |
| R12 | Small API load check with thresholds | No | full |
| R13 | Smoke check | No | full |

Rows R1, R2, R3 and R5 describe the target. Where the repo has no tests yet, the table says so, and the gap is a to-do, not something to hide.

## Using this in a real project

A single person scoring in isolation is the weakest version of this exercise. The better version:

1. **Score separately.** QE, a developer, and the product owner each score likelihood and impact without discussing it.
2. **Compare.** Where scores differ by two or more points, talk it through. The disagreement is the useful part, because it exposes different assumptions.
3. **Use evidence.** Defect history and change frequency beat gut feeling for likelihood. A module that broke three times last quarter is not a 2.
4. **Re-score regularly.** After a production incident, a new feature, or a refactor, scores change. Review them at least quarterly.
5. **Record what you accept.** Anything left at Low or untested is written down, with who accepted it.

## Limits of this method

- It ranks risks; it does not predict them. A Low-scored risk still happens sometimes.
- Likelihood scores drift toward the person's recent experience. Evidence reduces that bias but does not remove it.
- Numbers can imply precision that isn't there. Treat a 9 and a 10 as neighbours, not as different worlds.