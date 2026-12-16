# session-retro — improve your skills when the session ends

A single agent skill for **closing a coding session properly**: it reads what happened, finds
which skills misfired, and patches them with the smallest diff — plus a dated changelog.

Most "wrap up the session" prompts produce a summary that gets deleted with the session. This
skill instead produces **edits to files that outlive the session**.

## What it does

1. **Evidence** — lists the skills actually loaded (from the transcript and session logs), not
   every skill that exists.
2. **Diagnosis** — for each one: wrong trigger, skipped step, missing environment fact, or a
   command that failed as written.
3. **Patch** — targeted edit to `SKILL.md`: a pitfall line, a requirements line, a corrected
   command, or a fixed `description` so it routes next time.
4. **Record** — one line per skill in `skills/.session-retro-log.md`, dated, with the session id.

No evidence, no edit. It never rewrites a whole skill, never renames one, never creates new ones.

## Install

Copy the skill directory into your harness's skills folder:

```bash
# Vibe (global)
cp -r skills/session-retro ~/.vibe/skills/

# Claude Code (project)
cp -r skills/session-retro .claude/skills/

# Codex
cp -r skills/session-retro "${CODEX_HOME:-$HOME/.codex}/skills/"

# anything else that reads SKILL.md with YAML frontmatter
```

Then, at the end of a session: `/session-retro`, or just *"we're done, improve the skills from this
session"*. Vietnamese and English triggers are both in the description.

## Why the trigger wording is long

A skill only fires if its `description` matches how the human actually types. This one carries
the real phrasings — *"about to delete this session"*, *"wrap up"*, *"chốt phiên"*, *"sắp xoá
session"* — including undiacriticised Vietnamese. Edit that list to match your own habits; it is
the single highest-leverage line in the file.

## Pairs well with

- a **handoff** skill — when the next session, not the next skill, is what matters
- a **skill-authoring** skill — session-retro patches existing skills, authoring creates new ones

## Layout

```
skills/session-retro/SKILL.md   # the whole skill; no scripts, no dependencies
```

## License

MIT — see [LICENSE](LICENSE).
