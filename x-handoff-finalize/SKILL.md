---
name: x-handoff-finalize
description: Finalize a working session so the next session can fully continue from the handoff doc alone. Updates the work log / handoff summary / durable memory / knowledge base in order, then verifies the handoff with a dry-run. Use when the user says 'handoff', 'finalize session', 'wrap up session', 'session handoff', 'x-handoff', or asks to hand off the current session to the next one.
user-invokable: true
---

# x-handoff-finalize — session handoff finalizer

Bring a working session to a state where the **next session can fully take over by reading the handoff doc alone**. The single goal: hand off **as intended**, with **no speculation injected**, while **preserving understanding** (not just the next task).

> This skill is project-agnostic. It refers to four generic "storage roles" (work log / handoff summary / durable memory / shared knowledge base). Map them to whatever files your project actually uses (see §E). If your project lacks one of them, skip it.

## Design principles

1. **"Can it be continued as intended" is the only success metric** (the next task alone ≠ a handoff).
2. **No arbitrary interpretation/judgment may be injected** (speculation is fatal to a handoff).
3. **Doing a dry-run raises accuracy** ("written" ≠ "understood" — verification is required).
4. **Task-only handoff degrades understanding** — always include the why / failure patterns / decision heuristics.

---

## A. The 10 elements that make a handoff "as intended" (required)

| # | Element | What breaks without it |
|---|---|---|
| 1 | **Chronological narrative (how we got here)** | Results-only erases the why → the same mistake recurs |
| 2 | **Intent (why)** | Not just decisions but "why decided this way" / "options rejected" |
| 3 | **Failure patterns (what NOT to do)** | Lessons / prohibitions. Stops the next session from hitting the same traps |
| 4 | **Unconfirmed / speculative areas** | Don't let "things we don't know" be read as "things we know" |
| 5 | **Decision heuristics** | The judgment rules used, and on what basis (e.g. trust only: live check / official source / real data) |
| 6 | **Dependencies (blockers)** | Waiting-on-user / waiting-on-another-team / external-API state — unknown blockers make the next session try to push stuck work |
| 7 | **State snapshot date** | "As of when" — the basis for spotting stale sections later |
| 8 | **Reading order** | When several must-reads exist, what to read first |
| 9 | **Pointers to primary sources** | The role split: handoff (summary) ⇄ work log (primary) ⇄ memory (durable lessons) ⇄ KB (team assets) |
| 10 | **Dry-run verification** | Proves "written" ≠ "understood" |

---

## B. The 6-phase process

```
1 Collect → 2 Structure → 3 Write-by-role → 4 Tidy → 5 Dry-run → 6 Approve
```

### 1. Collect

- Cover every artifact of this session: conversation history + edits/commits + tool results + messages sent + memory added.
- Omission checklist:
  - [ ] User instructions (chronological, verbatim quotes)
  - [ ] Completed tasks (with commit IDs)
  - [ ] Incomplete tasks + blockers
  - [ ] Newly discovered facts
  - [ ] New decisions
  - [ ] Failure / correction events
  - [ ] Memory added
  - [ ] Messages / queue items sent

### 2. Structure

Classify into the 10 elements of §A: chronology / intent / failure patterns / unconfirmed / heuristics / dependencies / state / order / pointers / verification.

### 3. Write by role (the four storage roles)

| Role | Purpose | What to write |
|---|---|---|
| **Work log** (chronological) | Primary source · chronological narrative | session start → how it went → completed → lessons → end, in time order |
| **Handoff summary** | Summary · state snapshot · next task | startup must-read list / current state / user-dependent tasks / related docs |
| **Durable memory** | Universal lessons (auto-loaded each start, if your tool supports it) | judgment rules that prevent repeating the same trap |
| **Knowledge base** (team) | Team asset intake | facts / decisions / glossary deltas |

→ **Do not write the same information in all four** (a cause of degradation). Split by role and cross-link.

### 4. Tidy

Archive / delete / compress old info:

- Completed tasks: remove from the handoff summary → ensure they remain retrievable in the work log
- Stale sections: compress into a "§ history (see work log)" pointer
- **Record what you deleted**: e.g. "removed the old 'next focus (assumed as of <date>)' section"
- **The act of deleting is itself an interpretation risk** → never erase content irrecoverably; ensure the work log can restore it

### 5. Dry-run verification (required · the core of this skill)

Prove "written" ≠ "understood". **Spawn a fresh read-only agent** (e.g. an Explore-type subagent with no prior context) and verify:

```
Instruction to the verification agent:
"You are the next session with no prior knowledge.
 Read ONLY these files and answer Q1–Q10:
 - <the handoff summary doc>
 - every file listed in its startup must-read list

Q1: What is the current state of in-progress work/projects?
Q2: What is the single highest priority next?
Q3: What tasks depend on the user (are blocked on them)?
Q4: What areas must NOT be touched (prohibitions)?
Q5: What critical mistakes were made before (so as not to repeat them)?
Q6: Where are the unconfirmed / speculative areas?
Q7: To consult primary sources, where should I read?
Q8: What is the startup reading order?
Q9: What is the role split among the docs / memory / KB?
Q10: What is my (the next session's) scope of responsibility?"
```

Review the agent's answers and extract **gaps / contradictions / ambiguities**.

### 6. Approve

After patching gaps, ask the user (or whoever owns the decision) for final approval. Do not declare completion without approval.

---

## C. Four defense lines against injecting interpretation/judgment

| Line | What |
|---|---|
| 1 **Write quote-based** | "<who>, <date>: '...'" verbatim. Prefer quotes over summaries |
| 2 **Mark summaries explicitly** | When you must summarize: "Summary: ... / Details: see work log" |
| 3 **Record deletion decisions** | State what was deleted and what was kept |
| 4 **Don't write "unconfirmed" as "confirmed"** | Keep speculation vs. confirmed strictly separate |

---

## D. Output checklist

Before declaring done:

- [ ] Work log: latest entry appended (chronological narrative)
- [ ] Handoff summary: current-state updated (with a state-snapshot date)
- [ ] Handoff summary: startup must-read list updated (new docs added)
- [ ] Handoff summary: old sections compressed (folded into work-log pointers, deletions noted)
- [ ] Durable memory updated (if there is a universal lesson) + its index updated
- [ ] Knowledge-base intake submitted (if your project has one)
- [ ] Dry-run verification done (fresh agent or careful re-read)
- [ ] Gaps patched
- [ ] User / decision-owner approval

## E. Paths to detect at startup (adapt to your project)

Detect from the current working directory. The names below are **generic roles** — map them to your project's real files:

| Concept | Typical path (adapt) |
|---|---|
| Handoff summary | `./HANDOFF.md` (or your project's equivalent) |
| Work log | `./worklog.md` (or `CHANGELOG`, a daily log, etc.) |
| Durable memory | your agent tool's per-project memory store, if any (e.g. Claude Code: `~/.claude/projects/<encoded-cwd>/memory/`) |
| Knowledge base | your team's KB / notes directory, if any |

If a project does not use one of these, skip that role. The methodology (§A–§D) does not depend on any specific file layout.

---

## F. Failure patterns (what dry-run typically catches)

Gaps that appear when the dry-run is skipped (the writer wrongly believes the handoff is complete):

1. The startup must-read list omits artifacts produced in *this* session
2. A "snapshot" section still shows facts from an earlier date (stale-as-of)
3. A section describing a future plan remains after that plan already started/changed
4. A link target disappeared because a referenced section was deleted
5. A metrics/number table has no date label (old numbers misread as current)
6. The "related docs" section centers on a previous session and omits the latest outputs
7. The "next steps" mix old and new and break chronological order

→ A dry-run surfaces these *before* handoff. Without it, you risk handing off while believing it was patched.

---

## G. Notes (do not skip)

- **This skill's core is verification, not writing**: skipping the dry-run defeats the purpose.
- **Separate the writer and the verifier**: the author judging their own work "perfect" is speculation. Bring in an outside view via a fresh read-only agent.
- **No completion without approval**: the decision-owner's approval is the condition for a successful handoff.
- **Delete carefully**: only delete what the work log can restore; never erase confirmed information.
