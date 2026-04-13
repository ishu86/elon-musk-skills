# CLAUDE.md

This repository contains first-principles thinking skills for Claude Code. It is a skill pack, not an application.

## Project Structure

- `skills/` — Contains all 6 skill directories, each with a `SKILL.md`
- `README.md` — Project overview, installation, and usage
- `examples.md` — Detailed usage scenarios for each skill

## Skills

All skills follow the same interaction pattern: step-by-step, interactive, one step at a time. Claude asks questions, waits for user input, then proceeds to the next step. Never dump all steps at once.

| Skill | Directory | Purpose |
|-------|-----------|---------|
| `musk:debug` | `skills/musk-debug/` | 7-step root-cause debugging |
| `musk:simplify` | `skills/musk-simplify/` | 6-step aggressive simplification |
| `musk:design` | `skills/musk-design/` | First-principles system design |
| `musk:challenge` | `skills/musk-challenge/` | Assumption extraction and stress-testing |
| `musk:postmortem` | `skills/musk-postmortem/` | Structured failure analysis |
| `musk:cost` | `skills/musk-cost/` | Bottom-up cost decomposition and optimization |

## Principles Shared Across All Skills

1. **First-principles reasoning** — Decompose to fundamentals, strip assumptions, rebuild from constraints. Never accept "this is how it's usually done."
2. **Strict sequencing** — Each skill has an ordered protocol. Steps must not be skipped or reordered.
3. **Interactive execution** — One step at a time. Ask, wait, proceed. Skills are conversations, not reports.
4. **Minimal intervention** — Smallest fix, fewest components, least complexity that satisfies real constraints.
5. **Evidence over intuition** — Every claim must be backed by data, measurement, or logical derivation.

## When Editing Skills

- Each skill is self-contained in its `SKILL.md`
- The `description` field in frontmatter is used by Claude Code for skill discovery — keep it specific and front-load the use case
- Do not add `context: fork` — these skills are designed to run in the main conversation for interactive flow
- Do not add `disable-model-invocation: true` — these are reasoning skills with no side effects
- Keep the step-by-step interactive pattern. If a skill produces output without asking the user anything, it's broken.
