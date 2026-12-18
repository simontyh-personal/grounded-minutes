# Grounded Minutes (`grounded-minutes`)

> **Prevent context bloat and post-compaction hallucinations in AI coding agents** by separating *intent* (structured meeting minutes in `MINUTES.md`) from *live reality* (strict grounded verification via tools).

Works with **Antigravity**, **Claude Code**, **Cursor**, **Codex**, **Gemini CLI**, and any AI agent that supports `SKILL.md` skills.

---

## The Problem

Long AI coding sessions almost always break in the same two ways:

1. **Post-Compaction Amnesia:** You run `/compact` to free up the context window, and two turns later the agent re-proposes an architecture you already rejected, forgets a hard constraint, or loses track of what is still waiting on your input.
2. **Summary Hallucinations:** You keep a running summary file to fight amnesia, and the agent starts treating that summary as live truth—editing files, citing function names, or referencing config keys from stale memory instead of reading the actual source.

`grounded-minutes` fixes both by treating `MINUTES.md` as a **compact governance ledger** while requiring **live tool verification** before any edit or citation.

---

## Why Meeting Minutes? (Author's Note)

This skill comes from combining two perspectives—**Information Theory** and **real-world working experience**:

- **Information Theory tells us what *is* information—not what is worth keeping.** In Information Theory, any data that reveals something previously unknown carries information. In a long AI session, every stack trace, exploratory dead end, and verbose tool output technically contains "new information"—which is why raw chat history grows so fast and turns into noise.
- **Working experience tells us what to actually store.** In real-world work, teams don't keep raw transcripts of every discussion. We write **meeting minutes**: a compact record of *decisions settled, options ruled out, actions completed, and open blockers waiting on people*. Everything else lives in the actual documents and codebase, where you check it directly when needed.

`grounded-minutes` applies that exact filter to AI agents: keep only the decision-critical state in `MINUTES.md`, drop the noisy execution trail, and always verify live facts against real files and tools instead of memory.

---

## How It Works

```mermaid
flowchart LR
    A[Work / Multi-Turn Session] --> B[Task Boundary or Pre-Compact]
    B --> C[Update MINUTES.md\nDecisions · Do Not Retry\nCompleted · Blockers]
    C --> D["User Runs /compact\n(anchor on MINUTES.md)"]
    D --> E[Resume Next Turn:\nRead MINUTES.md for Intent]
    E --> F[Verify Live Files & Tools\nBefore Editing or Citing]
    F --> A
```

### The 4-Section State Schema (`MINUTES.md`)
1. **Settled Decisions & Constraints** — Includes explicit **`Do Not Retry (Rejected)`** entries with rationale so dead ends are never re-proposed.
2. **Completed State (Closed Actions)** — Concise outcomes + file/log paths (no raw logs or debugging chatter).
3. **Waiting on User (Open Blockers)** — Strictly unresolved human decisions; pruned immediately once answered.
4. **Active Assumptions & Caveats** — Temporary mocks, version limits, and unverified boundaries.

See a realistic filled-in example in [`examples/MINUTES.example.md`](./examples/MINUTES.example.md).

---

## Quick Install

Copy [`SKILL.md`](./SKILL.md) into your AI tool's skills directory:

| Tool | Global Skill Path | Project-Local Skill Path |
| :--- | :--- | :--- |
| **Antigravity** | `~/.gemini/config/skills/grounded-minutes/SKILL.md` | `.agents/skills/grounded-minutes/SKILL.md` |
| **Claude Code** | `~/.claude/skills/grounded-minutes/SKILL.md` | `.claude/skills/grounded-minutes/SKILL.md` |
| **Codex** | `~/.codex/skills/grounded-minutes/SKILL.md` | `.agents/skills/grounded-minutes/SKILL.md` |
| **Cursor** | `~/.cursor/skills/grounded-minutes/SKILL.md` | `.cursor/skills/grounded-minutes/SKILL.md` |
| **Gemini CLI** | `~/.gemini/skills/grounded-minutes/SKILL.md` | `.gemini/skills/grounded-minutes/SKILL.md` |

### Clone Directly (Example for Antigravity)

```bash
git clone https://github.com/simontyh-personal/grounded-minutes.git ~/.gemini/config/skills/grounded-minutes
```

> **Tip:** Add `MINUTES.md` (or `.agents/MINUTES.md`) to your project's `.gitignore` so session minutes never pollute version control.

---

## Recommended Companion Guardrails (For Best Results)

`grounded-minutes` solves **context retention and memory grounding**. Pairing it with these five complementary guardrails produces dramatically more reliable end-to-end agent sessions:

1. **Evidence-First Action Reporting:** Require the agent to report concrete outcomes (exact files changed, command exit codes, test counts, and errors) after every action—preventing silent failures or vague "done" summaries.
2. **Research → Plan → Approval Gate:** Enforce read-only discovery and explicit user approval before modifying files or running state-changing/destructive commands.
3. **Automated Verification (TDD / Linters / Typechecks):** Grounded file reading prevents stale-memory edits, while running tests and typechecks verifies behavioral correctness via tools rather than model confidence.
4. **Git & Workspace Hygiene:** Keep `MINUTES.md` gitignored, inspect `git status` and `git diff` before committing, and isolate work on branches for shared repositories.
5. **Progressive Disclosure for Skills:** Keep every `SKILL.md` short, focused, and trigger-driven (put bulky templates or examples in `examples/` or `references/`) so loading skills doesn't recreate the context bloat you are trying to eliminate.

---

## Repository Structure

```text
grounded-minutes/
├── SKILL.md                      # Main portable skill definition (~68 lines)
├── README.md                     # Documentation, origin & companion guardrails
├── examples/
│   └── MINUTES.example.md        # Realistic example of MINUTES.md in action
├── .gitignore
└── LICENSE                       # MIT License
```

---

## License

[MIT](./LICENSE)
