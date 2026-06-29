# Goal Writing Guide

Note - Aim for total length to be 3500 characters or less (<3500 characters in length)

## Quick Decision

Use a `/goal` when the task has:

- a durable objective,
- an evidence-based finish line,
- a path that may require several turns of investigation, testing, or iteration.

Use a normal prompt when the task is a one-line edit, a short explanation, a simple code review, or a question where the user wants one answer and then a stop.

## Strong Goal Formula

```text
/goal <desired end state>, verified by <specific evidence>, while preserving <constraints>. Start by reading <required source context>. Work in checkpoints: <how to inspect, change, test, and decide the next action>. Track progress in <file or final notes>. Stop only when <completion criteria>. If blocked or no valid paths remain, stop with <attempted paths, evidence gathered, blocker, and exact next input needed>.
```

## Single Goal Output Template

~~~markdown
**Goal: <short title>**

Use this when: <one sentence explaining when this is the right goal>.

```text
/goal <copy-ready standalone goal text>
```

Why this is shaped as a goal:
- Outcome: <measurable result>
- Verification: <evidence surface>
- Constraints: <non-regression and safety boundaries>
- Stop condition: <complete vs blocked>
~~~

## Goal Set Output Template

~~~markdown
# Goal Set: <workstream name>

## How to Use These Goals

Run these in order unless a later goal is explicitly independent. Each goal is self-contained and can be pasted into a fresh Codex session.

## Goal 1: <title>

Use this when: <scope and prerequisite>.

```text
/goal <copy-ready standalone goal text>
```

## Goal 2: <title>

Use this when: <scope and prerequisite>.

```text
/goal <copy-ready standalone goal text>
```

## Notes

- <sequencing, handoff, or shared risk notes>
~~~

## When to Split Goals

Split one request into several goals when any of these are true:

- Different completion standards are needed, such as "instrument events" vs "build dashboards".
- Different verification loops are needed, such as unit tests for code and browser checks for UI.
- One part requires external access, deployment, provider changes, approvals, or secrets while another can proceed locally.
- One part is discovery or audit work and another is implementation work.
- One part can be safely run in a fresh session before the rest is defined.
- The user needs a reference document with multiple copyable goals for separate sessions.

Keep one goal when the work has one coherent outcome, one main verification surface, and one obvious final report.

## Common Goal Patterns

### Implementation

```text
/goal Implement <feature or plan> in <repo/path>, verified by <test/build/browser/deploy command>, while preserving <APIs, UX, data, backwards compatibility, secrets, existing behavior>. Start by reading <docs/plans/files>. Work in checkpoints: inspect the current implementation, make scoped changes, run verification after each meaningful change, and choose the next action from the latest failures. Track progress in <progress file or final notes>. Stop only when the feature works and verification passes. If blocked, stop with the exact blocker, failed commands, attempted fixes, and the next input needed.
```

### Debugging

```text
/goal Find and fix <failure>, verified by <reproduction command/test/log/browser flow>, while preserving <constraints>. Start by reproducing the issue from <path/log/steps>. Between iterations, record the hypothesis, evidence, change, and verification result. Continue until the failure is fixed and the relevant regression checks pass. If reproduction cannot be achieved or all valid fixes are exhausted, stop with the strongest evidence, ruled-out causes, blocker, and next diagnostic step.
```

### Migration

```text
/goal Migrate <source system> to <target system> in <repo/path>, verified by <parity tests/build/browser screenshots/contract checks>, while preserving <user-visible behavior, rollback path, public APIs, data integrity>. Start by reading <migration plan/docs>. Work in checkpoints by migrating one bounded surface at a time, verifying parity before expanding scope. Stop only when the target path is live or ready according to <acceptance criteria> and legacy behavior remains safe. If blocked, stop with completed surfaces, failed parity checks, blocker, and exact next approval or input needed.
```

### Research or Audit

```text
/goal Produce an evidence-backed <research/audit/report> for <question>, using <source materials and paths>. Build a claim inventory, map each claim to evidence, verify feasible claims directly, and label proxy support separately from confirmed findings. End with a report that separates confirmed findings, approximate or proxy evidence, blocked claims, remaining uncertainty, and recommended next steps. Stop only when every major claim has a status and evidence. If key sources are unavailable, stop with the missing sources, affected claims, and what would unlock stronger verification.
```

### Performance or Experimentation

```text
/goal Improve <metric> from <baseline> to <target>, verified by <benchmark/eval command>, while keeping <correctness/security/user experience constraints> green. Start by recording the current baseline. Run small experiments, record each attempt and result in <EXPERIMENTS.md or progress notes>, and choose the next experiment from the latest evidence. Stop when the target is met and regression checks pass. If the target cannot be reached with valid changes, stop with the best result, attempted experiments, evidence, and remaining blocker.
```

## Checklist Before Finalizing a Goal

- Does the goal text include all context needed by a fresh session?
- Does it name one objective and one stopping condition?
- Does it specify concrete verification evidence?
- Does it preserve important constraints and safety boundaries?
- Does it tell the agent how to handle blockers?
- Does it avoid vague completion language such as "make it better" or "clean this up"?
- Does it require a final artifact or report when the work is not purely code?
- If there are multiple tasks, can each goal run independently without relying on "previous context"?
