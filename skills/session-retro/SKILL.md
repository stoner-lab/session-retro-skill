---
name: session-retro
description: "Session wrap-up that turns a finished conversation into concrete edits to the skills it used. Reads the transcript and session logs, finds which skills misfired (wrong trigger, skipped step, missing environment fact, broken command), then patches SKILL.md with the smallest diff and writes a dated changelog. Use when the user says: 'about to delete this session', 'we are done', 'wrap up', 'close the session', 'session debrief', 'improve the skills from this session', 'session-retro', 'session retro', 'retro', 'chốt phiên', 'tổng kết phiên', 'sắp xoá session', 'rút kinh nghiệm cho skill', 'cải thiện skill sau phiên' — also without diacritics: 'sap xoa session', 'xong viec roi', 'tong ket phien', 'rut kinh nghiem cho skill'. NOT for handoff to another person or session (use a handoff skill), NOT for deleting junk files, NOT mid-task while work is still running."
user-invocable: true
---

# Session retro — close the session, improve the skills

Run **once, at the end of a session**, before the user deletes or archives it. The point
is to turn what happened into real edits in skill files, not into a summary nobody reads.

## Step 0 — confirm the timing

Run when: the user says the session is about to be deleted, the work is finished, or they
invoke it directly. Do not run while work is still in flight, while a question is open, or
when the user actually wants a handoff document (use the handoff skill instead).

If the session is about to be deleted, finish every write **before** the user clicks
delete, and say so in the reply.

## Step 1 — gather evidence

1. List the skills that were **actually loaded** in this session, not every skill available.
   Sources: the transcript itself, plus the session log. Default locations:
   - Vibe: `$VIBE_HOME/logs/session/unified/<session_id>/chunks/*.json` — grep for
     `skill_content name=`.
   - Claude Code / Codex / other harnesses: use whatever transcript file the user points to,
     or the conversation in context if nothing is on disk.
2. For each loaded skill record:
   - did the first load match the task (routing correct or not),
   - which step of the skill was skipped or had to be redone,
   - which fact the skill was missing and had to be improvised (path, command name,
     environment condition, version-specific API),
   - tool errors that came from the skill's own instructions (wrong flag, wrong script path),
   - anything the user corrected: wording, format, ordering, tone.
3. Also record skills that **should** have loaded but did not — that is a description bug.

No evidence for a category means drop the category. Do not infer from a vague feeling that
"something felt off".

## Step 2 — classify, choose the fix

| Evidence | Fix |
|---|---|
| Skill never loaded although the task belonged to it | rewrite `description`: add the exact phrasing the user typed, with and without diacritics |
| Loaded but skipped a step or missed a warning | add a **Pitfalls** entry or one line inside the procedure, quoting the real error string |
| Missing environment fact (no API key, no binary, different version) | add a **Requirements** line stating what is and is not present |
| A command or script in the skill failed | replace it with the command that actually ran successfully in this session |
| Detail lengthy enough to bloat the body past ~200 lines | move it to `references/<topic>.md` and leave a one-line pointer |
| No evidence | change nothing |

Never: rewrite the whole SKILL.md, change `name`, rename the directory, create a new skill
(that is a skill-authoring job), touch archived or disabled skills, edit harness config.

## Step 3 — patch

- Use the smallest possible diff (a targeted edit, not a file overwrite).
- After each edit, re-read the file: frontmatter must still parse, `name` must match the
  directory, `description` must stay within the harness limit (1024 chars for Vibe/Claude).
- If you move content into `references/`, verify every path in SKILL.md still resolves.
- Never leave `TODO`, `(to be added)`, or empty sections behind.

## Step 4 — changelog

Append to a dated log inside the skills root, for example `skills/.session-retro-log.md`
(create it if missing), one block per session:

```
## 2026-12-10 · session 4f2b9c11
- blender: added pitfall — `BLENDER_EEVEE_NEXT` does not exist on 5.3 (real TypeError)
- playwright-browser: description gained "upload a file" (task matched, skill never routed)
- decks: no change — no evidence
```

One line per skill: what changed, or why nothing changed.

## Step 5 — report

Short:

1. Which skills were patched, and what changed (one line each)
2. Which were deliberately left alone, and why
3. Paths of every file written
4. A note that the session can now be deleted safely, once those files are in place

Do not paste the edited file contents back to the user.

## Requirements

- Offline. No network, no API key. Reads and writes only the skills directory and the session log.
- Session logs may be pruned or absent: then work from the transcript alone and say that
  evidence was partial.
- Archived skills are outside the active skills directory and are not edited; if a lesson
  belongs to one of them, record it in the changelog and leave restoring that skill to the user.
