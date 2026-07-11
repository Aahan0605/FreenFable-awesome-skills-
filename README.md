<div align="center">

# 🎭 Fable

**A full-potential development orchestrator skill for Claude Code.**

One skill that makes *any* Claude model — whatever you're currently running — build like a senior engineer with a design eye and a security habit.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-6b4fbb)](https://github.com/anthropics/claude-code)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#contributing)
[![Stars](https://img.shields.io/github/stars/Aahan0605/FreenFable-awesome-skills-?style=social)](https://github.com/Aahan0605/FreenFable-awesome-skills-/stargazers)

*If Fable saves you a redo, [star the repo](https://github.com/Aahan0605/FreenFable-awesome-skills-/stargazers) — it helps other people find it.* ⭐

</div>

---

## Why this exists

Most "do everything" prompts fail the same way: they make the model think harder about *everything*, which is slow and expensive, or they tell it to think less to save tokens, which produces sloppy work. Neither is right.

**Fable does neither.** It triages every task first, then applies exactly the amount of rigor that task actually needs — cheap and fast for a one-line fix, deep and adversarial for an auth rewrite. It never trades quality for tokens; it just refuses to spend tokens on things that don't buy quality.

## What it does

| | |
|---|---|
| 🧭 **Auto-routes by difficulty** | Scores every task on scope, ambiguity, risk, and novelty, then picks the tier — inline reasoning, a parallel fan-out of cheap subagents, or an escalation to the highest available model — automatically. No manual model-switching. |
| 🤖 **Extracts full agent potential** | Ships a battle-tested subagent brief template (self-contained context, one deliverable, explicit verification) so delegated work can't quietly underperform — plus an adversarial review pass for high-stakes changes. |
| 🎨 **Kills the "AI-generated" look** | A concrete banned-defaults list (purple gradient heroes, emoji icons, unthemed shadcn) plus a design-tokens-first, motion-system-first workflow, so UI output looks designed, not templated. |
| 🔒 **Audits like it's already live** | Runs a deployed-app-grade security pass — IDOR, data leakage, injection, RLS policies, secrets, headers — written for an app with real users and an active attacker, not a checklist to rubber-stamp. |
| 🔗 **Verifies the whole seam** | Checks the actual contract between frontend and backend (shapes, error envelopes, auth flow, cache invalidation, migrations) and proves it by driving a real flow, not by reading code and hoping. |
| ⚡ **Spends tokens where they count** | One explicit rule: cut *waste* — re-reads, narration, shallow retries — never cut *rigor*. The economy section names both lists so it can't quietly get lazy. |

## Install

Drop the `fable/` folder into your Claude Code skills directory:

```bash
git clone https://github.com/Aahan0605/FreenFable-awesome-skills-.git
cp -r FreenFable-awesome-skills-/skills/fable ~/.claude/skills/fable
```

That's it — no dependencies, no config. It's a personal (user-level) skill, so it's available in **every** project on your machine, with whichever model is powering the session.

## Use it

```
/fable build a settings page with theme + notification toggles, persisted to the API
/fable this app is going to production next week, harden it
/fable redesign the dashboard, it looks too generic
/fable the checkout flow breaks intermittently, find out why
```

Fable also triggers automatically (without the slash command) when you clearly ask for substantial build/redesign/harden/audit work — it stays out of the way for quick one-line edits, where the orchestration overhead isn't worth it.

## How it works

```
skills/fable/
├── SKILL.md                 # orchestrator: triage → route → execute → economy
└── references/
    ├── routing.md            # difficulty scoring, subagent brief template, adversarial review
    ├── frontend.md            # banned defaults, design tokens, motion system, finishing pass
    ├── security.md            # deployed-app threat model: auth, data leakage, injection, secrets
    └── fullstack.md           # frontend↔backend contract, scale/cache/migration checks, live proof
```

Only `SKILL.md` loads by default. The reference files load **per phase** — the security runbook only enters context when the task actually touches risk, the frontend guide only when there's a UI surface. That's most of how it stays cheap.

### The one rule that governs token spend

> **Cut waste, never rigor.**

Concretely, Fable will aggressively cut:
- redundant re-reads, unbatched tool calls, narrating routine steps
- subagents that return exploration transcripts instead of conclusions
- retry loops past two attempts (escalate instead of grinding)

And it will never cut, no matter how tempting the "savings" look:
- context in a subagent brief (an under-briefed agent guesses, and you pay for the guess *and* the redo)
- the plan on anything non-trivial
- verification — an unverified "done" that bounces back costs a full extra round trip
- model tier on judgment-heavy work

## Example: what "difficulty-based routing" actually looks like

| Task | Tier | What happens |
|---|---|---|
| Rename a prop across 3 files | **Easy** | Handled inline, no subagents, no plan — overhead would exceed the work. |
| Add a paginated settings page | **Medium** | One-paragraph plan, cheap explore agents only if the codebase is unfamiliar, verified by exercising the flow. |
| "The app is slow, find out why" | **Hard** | Written plan, highest-tier reasoning, subagent fan-out for independent chunks, full adversarial review before it's called done. |

Two failed attempts at any tier → auto-escalates one tier and re-approaches from scratch, instead of grinding the same failing approach a third time.

## Contributing

This repo is meant to grow into a small collection of high-leverage Claude Code skills, not just this one. Ideas, fixes, and new skills are welcome:

1. Fork the repo
2. Add or improve a skill under `skills/<your-skill>/`
3. Open a PR with a short description of what it does and when it should trigger

If you use Fable and it does (or doesn't) work well for you, open an issue — real usage feedback is what makes this better.

## License

[MIT](LICENSE) — use it, fork it, ship it.

---

<div align="center">

Built for developers who want frontier-quality output without babysitting model choice or token spend.

**[⭐ Star this repo](https://github.com/Aahan0605/FreenFable-awesome-skills-/stargazers) if Fable earns its keep.**

</div>
