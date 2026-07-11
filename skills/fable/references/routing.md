# Routing: getting frontier output from any model tier

The core insight: model quality is only half of output quality. The other half is the brief.
A mid-tier model with a precise, self-contained brief routinely beats a frontier model with a
vague one. This file makes both halves work.

## Tier calibration examples

Score honestly — the most expensive mistake is routing a HARD task as MEDIUM. When two
tiers both seem plausible, take the higher one: the cheapest run is the one you don't
repeat. Route work *down* only because it is mechanical, never to save tokens on judgment.

- **EASY (0–2):** rename a prop across 3 files · fix a CSS overflow · add a field to an
  existing form using the existing pattern · bump a dependency and fix the one type error.
- **MEDIUM (3–5):** add a settings page with 4 toggles persisted to the existing API ·
  debug why a list doesn't refresh after mutation · add pagination to an endpoint + UI.
- **HARD (6–8):** design the auth/session model · "the app is slow, find out why" ·
  a migration that reshapes user data · anything the user calls a redesign · any bug that
  survived two fix attempts.

## Effort and model, per delegated task

When spawning subagents (or calibrating your own effort inline):

| Work | Tier alias | Effort | Why |
|---|---|---|---|
| Codebase exploration, "find where X happens" | `haiku` | low | conclusions are cheap to verify |
| Mechanical edits from an exact spec | `haiku` | low | the spec did the thinking |
| Feature implementation from a written plan | `sonnet` | medium | plan constrains the search space |
| UI implementation from a design spec | `sonnet` | medium–high | taste lives in the details |
| Architecture, root-cause debugging, threat modeling | `opus` (highest) | high | errors here are expensive downstream |
| Adversarial review of finished work | `opus` (highest) | high | the reviewer must out-think the author |

If a tier is unavailable, substitute the nearest available and raise effort one notch.

## The subagent brief template

Every delegated task uses this shape. A subagent starts cold — anything you don't write,
it re-derives at your expense or guesses wrong.

```
TASK: <one sentence, imperative>
CONTEXT: <repo path; the 2–5 files that matter, with line refs; the one paragraph of
  background it cannot infer; relevant conventions ("this repo uses X for Y")>
DELIVERABLE: <exactly what to produce — files changed, or a structured answer>
CONSTRAINTS: <what NOT to touch; patterns to follow; "do not install new dependencies";
  "do not refactor beyond the task">
OUTPUT FORMAT: <"return: files changed + 3-line summary + how you verified" — never
  "explain your process">
VERIFY BEFORE RETURNING: <the one command or flow that proves the work>
```

Rules that prevent the classic failures:

- **One deliverable per agent.** "Implement X and also review Y" produces a mediocre X and
  a rubber-stamp Y.
- **Parallelize only what's independent.** Two agents editing overlapping files = merge
  hell. If chunks share a contract, define the contract yourself first, then fan out.
- **Never delegate the integration.** Subagents build parts; you assemble and own the seams.
- **Cap the loop.** An agent that returns garbage gets one refined re-brief, not three.
  Second failure → the brief is wrong or the tier is wrong; fix that instead.

## The adversarial review pass (HARD tier, and all Risk=2 work)

Spawn a reviewer at the highest tier with NO stake in the work. Brief:

```
You are reviewing a change you did not write. Your job is to find what's wrong, not to
approve it. Diff / files: <...>. Original requirement: <...>.
Attack in order: (1) correctness — inputs/states where this breaks; (2) security — can an
unauthenticated or wrong-user request reach anything it shouldn't; (3) contract — does the
frontend's assumption match what the backend actually returns, including error shapes;
(4) the requirement itself — does this do what was asked, or something adjacent.
Return only: findings ranked by severity, each with file:line and a concrete failure
scenario. If you find nothing, say what you checked so the "clean" verdict means something.
```

Findings come back → you (not the reviewer) decide fix vs. defer, fix inline, and re-verify
only the affected flows.

## When a whole-project audit is requested

For repo-wide sweeps (full security audit, migration across many files), sequential
subagents are too slow and one context can't hold it. If an orchestration facility exists
in the environment (e.g., a Workflow tool), use it: discover the work-list inline first
(cheap), then fan out one agent per item with the brief template, then a synthesis pass.
If not, batch the work-list into 3–5 sequential subagent calls grouped by subsystem.
Either way: log anything skipped — silent truncation reads as "covered everything."
