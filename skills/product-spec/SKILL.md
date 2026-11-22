---
name: product-spec
description: Writes and reviews product requirements documents, functional specs and user stories so that engineering, design and QA build the same thing, with the problem, scope, testable requirements, acceptance criteria and risks stated before work starts.
when_to_use: >-
  Use when someone asks for a PRD, a product spec, a feature spec, requirements, user stories, acceptance criteria, a story map, or a review of a spec someone else wrote, or says the team keeps building the wrong thing or arguing about what was agreed.
---

# Product spec

This skill turns an agreed problem into a document a team can build and test from. It sits in the Product band, after `problem-framing` and `prioritization` have decided what is worth building.

The governing idea: a spec is finished when QA could write a pass or fail check for every requirement without asking the author.

**Works with:** `problem-framing` owns the problem and its evidence · `prioritization` owns what is in scope this cycle · `success-metrics` owns the targets · `user-flows` owns the paths and failure states · `design-handoff` owns the design-to-engineering package · `design-docs` owns design decision records.

## Start here

| The situation | Go to |
| --- | --- |
| Asked for a PRD or a spec | **Pick the document first** below |
| No agreed problem yet | **Gate on the problem** below, then `problem-framing` if it fails |
| Writing user stories | **Stories name the need; criteria carry the detail** below |
| Reviewing a spec someone wrote | **Review by build damage** below |
| The design deliverable for engineering | `design-handoff` |

## Pick the document first

| | PRD | Functional spec |
| --- | --- | --- |
| Answers | What and why | How the product behaves |
| Written | Early, while scope can move | After requirements are agreed |
| Reader | Everyone: leadership, design, engineering, support | Engineering, design and QA |
| Holds | Problem, goals, people, stories, success metrics | Behavior, states, rules, performance targets, dependencies |

Still deciding what to build means a PRD. The technical spec (how the code achieves it) belongs to engineering; a product spec that prescribes architecture is a finding.

## Gate on the problem

Before any requirement, write three lines: the **problem** (the gap, as a fact), the **consequence** (who is hurt and how), and the **goal** (the improvement, not the solution). If there is no evidence for the problem, carry on with it marked unvalidated on the first page; never present it as established.

## Write the sections a team needs

1. Summary: what, for whom, and why now, in three sentences.
2. Problem, consequence and goal.
3. Scope: what is in, and **what is out**, per release.
4. People and stories.
5. Requirements, each traceable to the problem.
6. Acceptance criteria.
7. Dependencies, constraints and assumptions.
8. Success metrics, with the baseline and where it comes from.
9. Open questions, each with an owner.

Write what is missing rather than inventing it: "Requirement 3 has no target yet" is a correct line in a spec. A made-up number is not.

## Write requirements QA can test

- **No undefined adjectives.** "Fast" becomes "results appear within 2 seconds for 95% of searches"; "easy" becomes a task and a measure.
- **Cover the whole flow,** not the happy path: errors, interruptions, returning users, partial drafts (and how long a draft is kept), permissions, empty and very large data. `user-flows` has the checklist.
- **Testable covers more than function:** usability, performance and accessibility requirements get a check too ("meets WCAG 2.2 AA; keyboard path verified").

## Stories name the need; criteria carry the detail

- **Format:** As a [person from research], I want [action], so that [benefit]. Free form is fine when several roles or benefits will not fit one line, as long as who, what and why stay explicit.
- **Check each story against INVEST:** independent, negotiable, valuable, estimable, small, testable.
- **A story with no who or no why, or in technical words** ("Add login", "Improve dashboard performance"), is a task. Rewrite it from the need.
- **Filter types, edge cases and rules go in acceptance criteria,** written as given, when, then.
- **Split by user value** when a story spans several people or will not fit a cycle, never into technical layers.
- **A story map** runs problem, then capability, then stories, then tasks; every task traces up to a need.
- **Skip stories** when the spec already tells the team who, what and why.

## Dependencies, constraints and assumptions

- **Each dependency** is internal or external, with an owner and a date. External ones carry more risk; map the chain so one delay's knock-on effect is visible.
- **Constraints** cover budget, deadline, legacy technology and law, and say which of time, scope or quality is allowed to flex.
- **Each assumption** becomes a check with an owner, a deadline and a fallback if it proves false.
- **Early warnings:** a critical dependency with vague ownership, dates that disagree across teams, assumptions still unchecked after several cycles.

## Review and validation are different steps

Review checks the document's quality with engineering, design and the business. Validation is evidence from real users before the spec is final. A spec that says "validated" names the method, the participants and which requirements changed. Revisit the spec after reviews and after each release; it is a living document until the work ships.

Show the whole picture first, then the detail each team needs: annotated designs for frontend, data flows for backend, outcomes for leadership. Keep internal and external versions separate.

## Review by build damage

| Severity | What it causes |
| --- | --- |
| `Critical` | Teams build the wrong thing, or different things |
| `Serious` | Delivery breaks or drifts: missing dependency, untestable requirement, no exclusions |
| `Moderate` | Rework later: an unhandled failure path, a vague adjective |
| `Minor` | Hygiene: formatting, naming |

Flag missing decisions, not missing padding. Do not mark a PRD down for lacking the precision of a functional spec. Close with the top three fixes, each with a rewrite. These levels map onto the shared ladder in `full-review`.

## Evidence bar

A spec states facts, decisions and assumptions, and labels which is which. Numbers in it (targets, limits, performance budgets) come from a measured baseline, a decision someone owns, or are marked as assumptions to confirm. A user problem claimed without evidence is marked unvalidated. Competitor or market claims carry a source.

## Before you ship

| Symptom | What it means | Fix |
| --- | --- | --- |
| "Fast", "simple", "intuitive" in a requirement | Untestable | Replace with a measure |
| No out-of-scope list | Scope will grow silently | List the exclusions per release |
| Stories with no "so that" | Tasks wearing story clothes | Rewrite from the need |
| Only the happy path is specified | Engineering will invent the rest | Run the `user-flows` checklist |
| A target with no baseline | The number was invented | Mark it as an assumption or measure first |
| Architecture choices in the product spec | Wrong layer | Move them to engineering's technical spec |
| Assumptions listed but no owners | Nobody will check them | Owner, deadline and fallback for each |

## Reporting

**Format:** for a new spec, the document in the section order above, with open questions and unvalidated items marked. For a review, the top three fixes with rewrites, then findings by severity, then what works.

**Done when:** every requirement traces to the problem and has a check QA could run, scope names its exclusions, every assumption has an owner, and nothing in the document is invented.
