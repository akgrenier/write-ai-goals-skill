---
name: write-ai-goals
description: Draft strong standalone Codex /goal prompts and goal documents. Use when the user asks to write, rewrite, improve, split, decompose, or package Codex goals for long-running agent work; when a task needs a self-contained goal that can be pasted into a fresh session; or when several tasks need to be broken into a clear set of independently runnable goals with completion criteria, verification, constraints, blockers, and handoff context.
---

# Write AI Goals

## Overview

Use this skill to turn rough work into durable Codex `/goal` text. Produce either one complete goal or a goal document containing multiple independently runnable goals. The copy-ready `/goal` block has a hard ceiling of 3500 characters, including the opening `/goal` and all line breaks inside the block. Do not output a goal block over 3500 characters.

The output must stand alone. Assume the goal will be pasted into a fresh agent session with no access to the current conversation unless the goal itself names the required paths, docs, links, commands, constraints, and evidence.

## Workflow

1. Identify the real finish line.
   - Prefer a verifiable outcome over an activity list.
   - Convert vague requests such as "make this better" into measurable states, explicit artifacts, or evidence-backed reports.
   - If a task has no durable loop or no inspectable proof, say it is better as a normal prompt and still provide a tightened prompt if useful.

2. Gather only necessary context.
   - Include exact repo paths, source docs, issues, URLs, commands, branch names, environment assumptions, and known blockers when the user provides them.
   - If the context is missing but the user asked for a directly usable result, make conservative assumptions and label placeholders clearly.
   - Do not require the fresh agent to infer unstated context from the prior chat.

3. Choose one goal or many goals.
   - Write one goal when there is one coherent objective with one completion standard.
   - Split into multiple goals when work has separate finish lines, owners, verification loops, risk levels, or natural sequencing.
   - Avoid bundling unrelated backlog items into one `/goal`.

4. Write the goal text.
   - Include outcome, verification surface, constraints, working loop, progress tracking, completion criteria, blocked-stop condition, and final report requirements.
   - Give the agent enough freedom to choose the next action, but not enough freedom to redefine done.
   - Keep the goal scoped: narrow enough to audit, broad enough to allow investigation.
   - Keep each copy-ready `/goal` block at or below 3500 characters. This is a hard ceiling, not a target.
   - Before final output, count the exact characters in each `/goal` block, including `/goal` and line breaks. Use a script or other exact-count method when tools are available.
   - If any `/goal` block is over 3500 characters, trim and recount until it is within the limit. Do not estimate or claim compliance without counting.


5. Package for copying.
   - For one goal, provide a concise title, when to use it, and a copy-ready `/goal ...` block.
   - For multiple goals, create one document with an overview, sequencing guidance, and separate copy-ready `/goal ...` blocks.
   - Make each goal independently runnable. Do not say "as above", "use the previous context", or "continue the prior goal".

## Required Goal Anatomy

Every generated goal should answer these questions directly:

- Outcome: What must be true when the work is done?
- Evidence: Which tests, builds, reports, artifacts, screenshots, logs, benchmarks, deploy checks, or source materials prove it?
- Constraints: What must not change, regress, leak, deploy, publish, delete, rewrite, or mutate?
- Starting context: Which files, docs, URLs, branches, issues, plans, or commands must the agent read first?
- Loop: How should the agent choose the next action between iterations?
- Tracking: Should it maintain `PLAN.md`, `PROGRESS.md`, `EXPERIMENTS.md`, `CHECKLIST.md`, or a final report?
- Stop conditions: When is the goal complete, blocked, budget-limited, or unsafe to continue?
- Final answer: What should the agent report at the end?

For detailed patterns, split criteria, and templates, read `references/goal-writing-guide.md`.

## Output Rules

- Start copy-ready goal text with `/goal`.
- The copy-ready `/goal` block must be 3500 characters or fewer, including `/goal` and all line breaks inside the block. This is a hard ceiling.
- Count characters exactly before responding. If tools are available, use an exact method such as Python `len(goal_text)`. If the count is over 3500, trim and recount before output.
- After each copy-ready `/goal` block, include `Chars: N` with the exact count for that block.
- Use concrete nouns, exact paths, and exact commands where available.
- Prefer "verified by ..." and "while preserving ..." language.
- Include explicit blocked-stop language for missing access, failing verification, unavailable secrets, external approvals, unsafe mutations, or exhausted valid paths.
- Separate success from partial progress. A goal is not complete just because work was attempted.
- For research or audit goals, require a claim inventory and final report that separates confirmed findings, proxy evidence, blocked claims, and remaining uncertainty.
- For implementation goals, require tests/builds/browser checks/deploy checks that match the work, plus a summary of changed files and residual risk.
- For long experimental goals, require a compact progress log and a record of attempts so the agent does not repeat failed paths.
