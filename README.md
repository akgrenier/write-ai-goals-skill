# write-ai-goals

**An agent skill for turning messy tasks into copy-paste `/goal` prompts that actually finish.**

Long-running agent work breaks when the prompt is vague, the context lives only in chat history, and "done" means whatever the model feels like that turn. This skill teaches your agent how to package work into **standalone `/goal` blocks** — self-contained instructions a fresh session can run without asking you what you meant.

Built for [Codex](https://openai.com/codex) `/goal` workflows. Works equally well in Claude Code, Cursor, and other agents that support skills.

---

## The problem

| What usually happens | What you actually need |
|---|---|
| "Improve the auth flow" | A verifiable end state + proof it works |
| Context scattered across 40 chat turns | Paths, commands, and constraints inside the goal |
| One giant prompt mixing audit + implementation + deploy | Separate goals with separate finish lines |
| Agent declares victory after trying once | Blocked-stop language and evidence requirements |

A `/goal` is not a longer prompt. It is a **contract**: outcome, verification, constraints, working loop, and explicit stop conditions — packaged so another agent can pick it up cold.

---

## What this skill does

When invoked, the agent follows a fixed workflow:

1. **Find the real finish line** — measurable outcomes, not activity lists.
2. **Gather only necessary context** — repo paths, docs, commands, blockers; no "as discussed above."
3. **Choose one goal or many** — split when verification loops, risk, or sequencing differ.
4. **Write the goal text** — full anatomy below, hard **3500-character ceiling** per block.
5. **Package for copying** — title, when-to-use, copy-ready `/goal` block, exact char count.

Every output block is counted exactly (`Chars: N` after each goal). Over-limit goals get trimmed and re-counted — no vibes-based compliance.

---

## When to use `/goal` vs a normal prompt

**Use a `/goal` when the task has:**

- A durable objective that may take multiple investigation or implementation turns
- An evidence-based finish line (tests, builds, reports, deploy checks)
- Real risk of scope creep or ambiguous "done"

**Use a normal prompt when:**

- One-line edit, short explanation, quick code review
- Single answer, then stop — no iteration loop needed

The skill will tell you if your request is better as a tightened normal prompt instead of forcing a goal shape.

---

## Goal anatomy

Every generated goal answers these eight questions directly:

| Section | Question |
|---|---|
| **Outcome** | What must be true when work is done? |
| **Evidence** | What tests, builds, artifacts, or reports prove it? |
| **Constraints** | What must not regress, leak, deploy, or mutate? |
| **Starting context** | Which files, docs, URLs, branches, or commands to read first? |
| **Loop** | How should the agent choose the next action between iterations? |
| **Tracking** | `PLAN.md`, `PROGRESS.md`, `EXPERIMENTS.md`, or final report? |
| **Stop conditions** | Complete, blocked, budget-limited, or unsafe to continue? |
| **Final answer** | What should the agent report at the end? |

### The formula

```text
/goal <desired end state>, verified by <specific evidence>, while preserving <constraints>.
Start by reading <required source context>.
Work in checkpoints: <inspect, change, test, decide next action>.
Track progress in <file or final notes>.
Stop only when <completion criteria>.
If blocked or no valid paths remain, stop with <attempted paths, evidence, blocker, next input needed>.
```

### Example (abbreviated)

```text
/goal Fix the checkout timeout on mobile Safari in apps/web, verified by
`pnpm test checkout` and a manual flow on iOS Simulator, while preserving
existing Stripe webhook handling and cart persistence. Start by reading
apps/web/src/checkout/ and docs/checkout-flow.md. Work in checkpoints: reproduce,
hypothesize, patch, re-run tests after each change. Track in PROGRESS.md.
Stop only when the timeout is gone and regression tests pass. If reproduction
fails on desktop only, stop with environment notes, ruled-out causes, and
the exact device/OS needed to continue.
```

Full patterns for implementation, debugging, migration, research, and performance work live in [`write-ai-goals/references/goal-writing-guide.md`](write-ai-goals/references/goal-writing-guide.md).

---

## Installation

Clone this repo, then copy the skill folder into your agent's skills directory.

### Claude Code

```bash
git clone https://github.com/akgrenier/write-ai-goals-skill.git
cp -r write-ai-goals-skill/write-ai-goals ~/.claude/skills/write-ai-goals
```

### Cursor

```bash
git clone https://github.com/akgrenier/write-ai-goals-skill.git
cp -r write-ai-goals-skill/write-ai-goals ~/.cursor/skills/write-ai-goals
```

For project-scoped use, copy into `.cursor/skills/write-ai-goals/` inside your repo instead.

### Codex

Copy `write-ai-goals/` into your Codex skills path and reference it from your agent configuration. The included [`agents/openai.yaml`](write-ai-goals/agents/openai.yaml) provides a default display name and starter prompt.

---

## Usage

Once installed, ask your agent to use the skill explicitly:

```text
Use write-ai-goals to turn this into a standalone Codex /goal I can paste into a fresh session.
```

Or point it at a specific task:

```text
Use write-ai-goals to split this migration into independently runnable goals with verification for each.
```

**Good inputs:** rough task descriptions, Linear issues, plan docs, "I need three goals for X/Y/Z."

**What you get back:**

- For one task: title, when-to-use, copy-ready `/goal` block, char count.
- For multiple tasks: a goal document with sequencing notes and separate blocks — each runnable without prior context.

---

## Repository structure

```text
write-ai-goals/
├── SKILL.md                          # Core skill instructions (agent reads this)
├── agents/
│   └── openai.yaml                   # Codex agent interface metadata
└── references/
    └── goal-writing-guide.md         # Patterns, split criteria, templates
```

---

## Design principles

These are intentional constraints, not accidents:

- **3500-character hard ceiling** — forces prioritization; goals must be dense, not encyclopedic.
- **Standalone by default** — if context isn't in the goal, it doesn't exist for the next session.
- **Verification over intent** — "verified by …" beats "try to …"
- **Blocked-stop is success** — stopping with evidence and a clear next input beats thrashing.
- **Split early** — different finish lines deserve different goals, not one mega-prompt.

---

## Contributing

Issues and PRs welcome. If you have a goal pattern that consistently works well, add it to `references/goal-writing-guide.md` with a concrete template.

---

## License

MIT — see [LICENSE](LICENSE).
