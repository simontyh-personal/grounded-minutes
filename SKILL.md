---
name: grounded-minutes
description: >-
  Prevent context bloat and post-compaction hallucinations by maintaining structured meeting minutes (decisions, rejected options, completed artifacts, user blockers) paired with strict grounded verification before acting. Use before compacting context, at task boundaries, or when resuming multi-turn work.
---

# Grounded Meeting-Minutes Context Management

## Core Principle

Treat conversational history as transient and lossy. Preserve intent and decisions in a compact, structured state block (`MINUTES.md`), while treating environment and factual reality as something that must always be verified via grounded tools—never assumed from memory.

## When to Trigger

- **Before running `/compact` or `/clear`:** Externalize state first so compaction cannot erase critical constraints.
- **At task or decision boundaries:** Whenever a sub-task finishes, a design choice is settled, or execution pauses for user input.
- **When resuming work:** Read `MINUTES.md` first to restore governance state without re-reading raw chat history.

## State Schema (`MINUTES.md`)

**Storage Location:** Store `MINUTES.md` in a gitignored workspace path (e.g., `.agents/MINUTES.md` or `MINUTES.md` in `.gitignore`), or in the agent's session scratch/artifact directory if available. Do not commit it to version control unless explicitly requested.

Maintain `MINUTES.md` using strictly these four sections. Keep entries concise, factual, and free of conversational fluff.

```markdown
# Session Minutes
> Last updated: YYYY-MM-DD — [Current focus/milestone]

## 1. Settled Decisions & Constraints
- [Decision]: [Brief rationale]
- **Do Not Retry (Rejected):** [Option/approach ruled out] — [Reason it failed or was rejected]

## 2. Completed State (Closed Actions)
- [Artifact/Action]: [Outcome] (Evidence/Path: `path/to/file_or_log`)

## 3. Waiting on User (Open Blockers)
- [Question or approval needed from user before proceeding]

## 4. Active Assumptions & Caveats
- [Temporary mock, version constraint, rate limit, or unverified boundary]
```

## Operational Rules

### Rule 1: Compress Execution, Not Decisions

- Assume any action listed under **Completed State** has already been executed; omit raw command outputs, stack traces, and step-by-step debugging chatter.
- Always record why an option was rejected (**Do Not Retry**) so future turns do not re-propose dead ends.
- Keep **Waiting on User** strictly limited to unresolved items requiring human input. Remove items immediately once answered.
- Keep `MINUTES.md` compact (target under ~80 lines): prune superseded assumptions and collapse older completed sub-steps into concise milestone lines.

### Rule 2: Grounded Verification Over Memory (Anti-Hallucination Guardrail)

- **Minutes track intent, not live state:** Never rely on `MINUTES.md` as proof of current file contents, API schemas, or external facts.
- **Verify before modifying or citing:** Before editing an artifact marked "Completed" or referencing specific identifiers (function names, line numbers, config keys, IDs), inspect the actual source via file read, search, or tool call.
- **Cite or check:** If a detail is not explicitly written in `MINUTES.md` and cannot be verified via a tool, ask the user rather than guessing.

### Rule 3: Compaction Protocol

When preparing to compact or hand off context:

1. Update `MINUTES.md` with any new decisions, rejected paths, completed artifacts, and open user questions from recent turns.
2. Prune resolved blockers from **Waiting on User**.
3. Prompt the user to run compaction with explicit preservation focus (e.g., in slash-command environments):
   ```text
   /compact keep references to MINUTES.md, settled decisions, rejected approaches, and open user questions
   ```
4. On the next turn, anchor responses to `MINUTES.md` and re-ground against live files/tools as needed.
