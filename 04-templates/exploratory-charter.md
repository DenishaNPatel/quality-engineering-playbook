# Exploratory Testing Charter Template

**Status:** Draft v1 · **Last reviewed:** 12/04/2026

Exploratory testing is simultaneous learning, test design, and execution. It finds problems nobody thought to write a test for. It still needs structure: a **charter** says what to explore and why, a **time box** limits the session, and a **debrief** turns what was learned into action.

## When to use it

- A new feature, before or alongside automation
- A risky change in a high-scoring area of the [risk matrix](../01-test-strategy/risk-matrix.md)
- After a production defect, to look for relatives of the bug
- When automated checks all pass but something feels off

## Charter format

> **Explore** [a target]
> **With** [resources, tools, or techniques]
> **To discover** [information or risks]

A good charter is narrow enough to finish in one session and broad enough to leave room for discovery.

| Too vague | Better |
|---|---|
| Test checkout | Explore the checkout payment step with invalid and boundary card and address data to discover how errors are shown and whether any input corrupts the order |
| Test search | Explore product search with special characters, very long input, and fast repeated queries to discover failures in results, errors, and performance |

## Session template

```markdown
# Session: [short name]

**Charter:** Explore [target] with [resources] to discover [information].
**Tester:** [name]        **Date:** [date]
**Time box:** [60 / 90 minutes]        **Build and environment:** [version, URL, browser]

## Setup
[Accounts, data, tools, anything prepared in advance]

## Notes (timestamped as you go)
[00:05] Started with ...
[00:20] Noticed ... Tried ...
[00:41] Something odd: ...

## Bugs (link or write up using the bug report template)
- [title / link]

## Questions and doubts
- [things to ask the team or product owner]

## Ideas for automation
- [checks worth turning into automated tests]

## Areas not covered
- [what you did not reach, and why]

## Debrief (5 to 10 minutes with a teammate)
- What did we learn about the product?
- What are the biggest risks now?
- What should the next session explore?
- Did the charter fit, or should it change?
```

## Running a session

1. **Prepare.** Write the charter, set up accounts and data, and clear distractions.
2. **Start the clock.** Time-box it to 60 to 90 minutes. Shorter loses focus, and longer drifts.
3. **Take notes as you go.** Short timestamped lines, enough to retrace your path.
4. **Follow your curiosity, but stay on the charter.** If a tangent looks valuable, note it as a new charter and return.
5. **Stop at the end of the time box.** Write up the bugs, then debrief.

## Heuristics to prompt ideas

A mnemonic by James Bach, **SFDIPOT**, helps when you run out of ideas:

| Letter | Prompt | Example for an online store |
|---|---|---|
| **S**tructure | What is it made of? | Pages, components, services, database |
| **F**unction | What does it do? | Search, cart, payment, login |
| **D**ata | What does it process? | Boundaries, empty, huge, special characters, different countries |
| **I**nterfaces | How does it connect? | UI, API, third-party services |
| **P**latform | What does it run on? | Browsers, devices, screen sizes, network speed |
| **O**perations | How is it really used? | Impatient users, back button, two tabs, interrupted actions |
| **T**ime | When does it matter? | Timeouts, expiry, concurrent users, time zones |

Other common prompts: boundaries (minimum, maximum, one past), interruptions (refresh, back, close), permissions (a different role, no login), and "what if the network is slow or fails."

## Example charter (no results claimed)

```markdown
# Session: Checkout address validation

**Charter:** Explore the checkout address form with boundary values, special
characters and mismatched country and postal code pairs to discover whether
validation errors are clear and whether bad data can reach an order.
**Time box:** 60 minutes
**Setup:** Seeded customer account, a product in the cart, browser dev tools open.
**Ideas to start:** very long street names, emoji, leading spaces, a postal code
for a different country, empty required fields, pasting instead of typing.
```

## Pairing

Two people in a session (one driving, one taking notes and suggesting ideas) often find more than two working alone. A developer plus a tester brings very different mental models.

## Honest limits

- Results depend on the tester's skill and curiosity. Coaching and debriefs raise the floor.
- Findings are only as good as the notes. Without notes, a session cannot be repeated or reviewed.
- Exploration does not replace regression checks, and the reverse also holds.