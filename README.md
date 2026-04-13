# elon-musk-skills

> Elon Musk first-principles inspired skills for Claude Code

Six interactive skills that apply Musk-style engineering reasoning to debugging, design, simplification, decision-making, failure analysis, and cost optimization.

These are not generic prompts. Each skill enforces a structured, step-by-step protocol that prevents common reasoning failures — skipping reproduction before debugging, optimizing before simplifying, patching symptoms instead of fixing root causes.

## Start Here

**The three most useful skills** — if you only install three, pick these:

- **`/musk:debug`** — Stops you from guessing fixes. Walks through systematic root-cause isolation before touching code.
- **`/musk:simplify`** — Stops you from optimizing bloat. Forces the right sequence: question → delete → simplify → then optimize.
- **`/musk:design`** — Stops you from over-engineering. Strips assumptions and builds the minimal system that satisfies real constraints.

## All Skills

| Skill | Command | Use when... |
|-------|---------|-------------|
| **Debug** | `/musk:debug` | Stuck on a bug. Systematic root-cause isolation in 7 steps. |
| **Simplify** | `/musk:simplify` | A system feels over-engineered. Follows the strict optimization order: question → delete → simplify → optimize. |
| **Design** | `/musk:design` | Building something new. Decomposes constraints, strips assumptions, builds minimal architecture. |
| **Challenge** | `/musk:challenge` | About to commit to a plan. Extracts hidden assumptions and stress-tests each one. |
| **Postmortem** | `/musk:postmortem` | Something broke. Structured failure analysis that extracts lessons and prevents recurrence. |
| **Cost** | `/musk:cost` | Something is too expensive. Bottom-up cost decomposition to find and attack the dominant cost term. |

## Installation

### Option A: Global (all projects)

Copy the skills to your personal Claude Code skills directory:

```bash
cp -r skills/musk-* ~/.claude/skills/
```

### Option B: Per-project

Copy into a specific project's `.claude/skills/` directory:

```bash
cp -r skills/musk-* /path/to/your/project/.claude/skills/
```

### Option C: Symlink (stays in sync with this repo)

```bash
for skill in skills/musk-*; do
  ln -s "$(pwd)/$skill" ~/.claude/skills/$(basename "$skill")
done
```

## Usage

Once installed, invoke any skill from Claude Code:

```
/musk:debug
/musk:simplify
/musk:design
/musk:challenge
/musk:postmortem
/musk:cost
```

Each skill is **interactive** — Claude walks through the protocol step by step, asks questions at each stage, and waits for your input before proceeding. No data dumps, no skipping ahead.

## How They Work

All skills are grounded in three principles from Musk-style engineering:

1. **First-principles reasoning** — decompose to fundamentals, strip assumptions, rebuild from constraints
2. **Strict sequencing** — never optimize before simplifying, never simplify before deleting, never fix before reproducing
3. **Minimal intervention** — smallest fix, fewest components, least complexity that satisfies real constraints

Each skill is a `SKILL.md` file containing structured instructions that guide Claude's behavior when invoked. See [examples.md](examples.md) for detailed usage scenarios.

## Skill Details

### `/musk:debug` — First-Principles Debugger

7-step protocol: define failure precisely → reproduce and minimize → trace data flow → identify broken assumptions → locate root cause → fix minimally → verify globally.

Prevents: guessing fixes, patching symptoms, skipping reproduction.

### `/musk:simplify` — Aggressive Simplification

6-step optimization order: question requirements → delete parts → simplify architecture → optimize performance → increase iteration speed → automate.

Prevents: optimizing before simplifying, keeping components "just in case", premature abstraction.

### `/musk:design` — First-Principles System Design

7-step design protocol: understand problem → decompose constraints → strip assumptions → define minimal architecture → estimate cost floor → identify tradeoffs → recommend and iterate.

Prevents: over-engineering, designing for hypothetical requirements, choosing tech by popularity.

### `/musk:challenge` — Assumption Destroyer

6-step stress test: understand the plan → extract every assumption → test each (fundamental vs. accidental) → find the bottleneck → generate alternatives → revised recommendation.

Prevents: analogy-based reasoning, hidden assumptions, sunk cost thinking.

### `/musk:postmortem` — Failure Analysis

6-step analysis: define what failed → build timeline → isolate root cause → assess contributing factors → extract lessons → update strategy.

Prevents: blame framing, narrative without causation, shallow fixes ("we'll be more careful").

### `/musk:cost` — Bottom-Up Cost Audit

7-step cost analysis: identify what's expensive → decompose cost components → find dominant term → estimate theoretical minimum → find the waste → recommend reductions → summary with ROI.

Prevents: optimizing non-bottlenecks, using percentages without absolutes, ignoring engineering time as cost.

## Project Structure

```
elon-musk-skills/
├── skills/
│   ├── musk-debug/SKILL.md
│   ├── musk-simplify/SKILL.md
│   ├── musk-design/SKILL.md
│   ├── musk-challenge/SKILL.md
│   ├── musk-postmortem/SKILL.md
│   └── musk-cost/SKILL.md
├── README.md
├── examples.md
├── CLAUDE.md
└── .gitignore
```

## License

MIT
