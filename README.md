# x-handoff-finalize (portable Claude Code skill)

A single-file, project-agnostic [Claude Code](https://claude.com/claude-code) skill that finalizes a working session so the **next session can fully continue from the handoff doc alone** — with a built-in dry-run that proves the handoff is actually understandable.

No dependencies. No config. No API keys. Just one `SKILL.md`.

## Install (≈10 seconds)

Copy the `x-handoff-finalize/` folder to **one** of these locations:

- **All projects (user-level):**
  ```
  ~/.claude/skills/x-handoff-finalize/
  ```
- **One repo only (project-level):**
  ```
  <your-repo>/.claude/skills/x-handoff-finalize/
  ```

That's it. Claude Code auto-discovers the skill on the next launch.

```bash
# example (user-level)
cp -r x-handoff-finalize ~/.claude/skills/
```

## Use

In Claude Code, run:

```
/x-handoff-finalize
```

or just say `handoff`, `finalize session`, `wrap up session`, etc.

## What it does

Runs a 6-phase handoff: **Collect → Structure → Write-by-role → Tidy → Dry-run → Approve**, ensuring the handoff carries the 10 elements that make it continuable *as intended* (chronology, intent, failure patterns, unconfirmed areas, decision heuristics, dependencies, state date, reading order, source pointers, dry-run). The **dry-run** spawns a fresh read-only agent that reads only the handoff and answers 10 takeover questions — surfacing gaps before you hand off.

## Adapt to your project

The skill refers to four generic "storage roles" — map them to whatever your project uses (and skip any you don't have):

| Role | Typical file |
|---|---|
| Handoff summary | `HANDOFF.md` |
| Work log | `worklog.md` / `CHANGELOG` / a daily log |
| Durable memory | Claude Code per-project memory (optional) |
| Knowledge base | your team's notes dir (optional) |

The methodology does not depend on any specific file layout — see `SKILL.md` §E.

## License / origin

Generic session-handoff methodology. Personal/organization-specific configuration has been stripped; safe to share.
