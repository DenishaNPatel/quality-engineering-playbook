# Onboarding Guide: New Quality Engineer

**Status:** Draft v1 · **Last reviewed:** 12/04/2026

A plan for a new quality engineer joining a team that works like the sample project (Playwright framework, GitHub Actions, the documents in this repository). It covers what to do in the first days, how to build confidence in the first month, and how the mentor should help. Anything marked as a placeholder in square brackets is team-specific.

## Goals

By the end of the first month, a new engineer should be able to:

1. Run the test suite locally and explain what each part does.
2. Read a failing CI run and say whether it is a product bug, a test bug, or an environment problem.
3. Add a test at the right level and get it through review.
4. Explain, in their own words, how this team decides what to test and what not to.

The point is **independent, confident contribution**, not memorising the codebase.

## Before day one (mentor and manager)

- [ ] Accounts and access: source repository, CI, issue tracker, chat, test environments
- [ ] Laptop ready, or a clear setup guide with the right versions
- [ ] A mentor named, with time set aside in their calendar
- [ ] A first-week plan shared in advance
- [ ] A small, safe first task chosen
- [ ] Introductions to the people they will work with

## Day 1: orientation

Aim for a working checkout of the project and a green local run, and nothing more.

- [ ] Meet the team, and learn who to ask about what
- [ ] Clone the repositories and install the prerequisites (Node, Docker, an editor)
- [ ] Start the application under test and open it in a browser
- [ ] Run the smoke tests locally and see them pass
- [ ] Read the [principles](../00-principles.md) (about 15 minutes)

If setup takes all day, that is a finding. Write down what went wrong, and fix the setup guide.

## Week 1: understand how we work

| Day | Focus | Activity |
|---|---|---|
| 2 | The product | Use the application as a customer would, and write down five questions |
| 2 | The strategy | Read the [test strategy](../01-test-strategy/test-strategy.md) and the [risk matrix](../01-test-strategy/risk-matrix.md) |
| 3 | The framework | Read the repository's README. Run each test folder separately and read a few tests |
| 3 | Standards | Read the [test code standards](../02-automation/test-code-standards.md) |
| 4 | CI | Open recent CI runs. Find the logs, the report, a trace, and a screenshot of a failure |
| 4 | Failures | Pair with the mentor on investigating a failing or flaky test |
| 5 | First contribution | Merge a small change (see "First tasks" below) |
| 5 | Retro | 30 minutes with the mentor: what was confusing, what was missing |

## Weeks 2 to 4: build skill and independence

- **Own a small area.** For example, one page object or one API resource, with its tests.
- **Review others' pull requests.** Using the [code review checklist](code-review-checklist.md), after seeing the mentor do it first.
- **Run one exploratory session.** Use the [charter template](../04-templates/exploratory-charter.md), then debrief with the mentor.
- **Triage one week of failures.** Classify each as product bug, test bug, or environment, and propose a fix.
- **Learn the release process.** Sit in on a release readiness discussion and read the [quality metrics](../03-metrics/quality-metrics.md).
- **Write one thing down.** A short note on something that confused you, so the next person does not hit it.

## First tasks, easiest to hardest

Pick tasks that finish quickly, teach something, and are safe if something goes wrong.

| Level | Task | What it teaches |
|---|---|---|
| 1 | Fix a typo or update a README line | The pull request and review process |
| 2 | Replace a fragile locator with a role or test ID | Locator standards, page objects |
| 3 | Add a data row to an API data-driven test | Test data, the API layer |
| 4 | Investigate a flaky test with repeated runs and the trace viewer | The [flaky test policy](../02-automation/flaky-test-policy.md), debugging |
| 5 | Add a test for a gap marked "none" in the risk matrix | Risk thinking, choosing a level |
| 6 | Propose and implement an improvement to the framework | Design, trade-offs, communicating change |

## How a new engineer should work

- **Ask early.** Fifteen minutes stuck is the right moment to ask, and two hours is too late.
- **Say what you tried** when asking. It speeds up the answer and teaches the debugging.
- **Prefer small pull requests.** They get reviewed faster and teach more.
- **Take notes.** What confused you is the most valuable feedback for the team.
- **Question things politely.** Fresh eyes spot problems nobody else sees. "Why do we do it this way?" is a good question, not rudeness.
- **Do not hide mistakes.** A red build or a wrong assumption reported early is cheap. Late is expensive.

## Guide for the mentor

The mentor's job is to build someone who no longer needs them.

| Practice | How |
|---|---|
| **Pair first, then watch, then step back** | Do a task together, let them drive while you watch, then let them work alone and review afterwards |
| **Let them struggle a little** | Ask "what have you tried?" before answering. Rescue after a reasonable time |
| **Explain the why** | "We avoid sleeps because they hide timing bugs" teaches more than "do not use sleeps" |
| **Review kindly and specifically** | Use the labels in the review checklist, and praise good work |
| **Share context** | History, past incidents, and unwritten rules are what a document cannot hold |
| **Be available but not hovering** | Regular check-ins beat constant interruption |
| **Admit what you do not know** | It models the habit you want to see |

Checking in:

- **Daily** in week 1, for 10 minutes: blockers and questions.
- **Weekly** after that, for 30 minutes: what went well, what is hard, what next.

## Signs it is going well

| By | Looks like |
|---|---|
| End of week 1 | Runs the suite locally, found the CI logs and report, merged one small change |
| End of week 2 | Reads a failing run and has a hypothesis about the cause |
| End of month 1 | Writes a test at the right level that passes review with few changes, and reviews someone else's pull request usefully |
| Month 2 to 3 | Owns an area, suggests improvements, and helps the next new joiner |

These are signals, not a performance test. A slower start usually points to a gap in the onboarding material.

## Common problems

| Problem | What to do |
|---|---|
| Setup instructions are out of date | Fix them as part of the first task, and thank the newcomer |
| Overwhelmed by the amount of information | Narrow the focus to one thing per day. Re-read less, run more |
| Afraid to ask questions | Mentor models asking questions. Make it normal and welcome |
| Tests pass locally but fail in CI | Pair on comparing environments: versions, data, parallelism, timing |
| Too much work too soon | Reduce scope, protect time for learning |
| Becoming dependent on the mentor | Ask "what would you try?" more, and answer less |

## After onboarding

Hold a short retrospective at the end of the first month and ask the new engineer what to change in this document and in the setup. Then update it in a pull request, like code.

## Honest limits

- This is a general plan. Real teams have their own tools, history, and people, and the guide should be adapted, not followed to the letter.
- Pacing differs between people. Someone with ten years of experience may skip steps, and someone changing careers may need more.
- A document cannot replace a welcoming team. The best onboarding is a mentor who has time and cares.