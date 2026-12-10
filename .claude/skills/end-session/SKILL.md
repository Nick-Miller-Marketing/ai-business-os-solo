---
name: end-session
description: Close a working session. Summarise what was done, add dated notes to the stories worked on, check whether any docs need updating, and offer a commit. Use when the owner says "end session", "wrap up", "close out" or "we're done for today".
---

> AI Kanban OS (solo), created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com).

# End session

Do the steps in order.

## 1. Summary

Write 3 to 5 bullets on what this session did. Be specific: files, decisions, problems solved.

## 2. Notes on the board

For each story worked on this session, add a dated note to its page body (under a "Session notes" heading; add the heading if it's missing):

- What was done, with links.
- What's left.
- Any decision the owner made, in their exact words, if it isn't already on the page.

Then update the story's current-state block at the top if anything in it changed (done or not, next step, blockers).

If a story or context page you wrote to is now over about 2,500 words, trim it as described under "Keep story and context pages lean" in `AGENTS.md`.

Rules:

- Notes go in the page body, never only in a comment.
- Notes go on stories and context pages only, never on a domain or epic page (see "Writing to the board" in `AGENTS.md`).
- Don't create an epic or domain without the owner's yes to that specific one; suggest it in step 5 instead. Adding a story to To do is fine. Move a status only when the criteria in `AGENTS.md` ("Agents move the cards, against written criteria") are met: if a story's done-when is all met, move it to Done with a note listing each item and its proof; if not, say what's left.
- If work this session doesn't match any story, list it in step 5 as a question.
- If the board connector fails, reconnect it or tell the owner. Don't skip the notes.

## 3. Docs check

Check whether this session means any of these need an update:

- `AGENTS.md` (new rule from the owner, a domain added or archived)
- the domain's `AGENTS.md` or `context.md`
- board context pages (durable facts other agents will need)

Make clear, small updates. Ask before changing a rule.

## 4. Commit (only with the owner's yes)

If this folder is not a git repo, skip this step and say so.

Show the files that would be committed and a proposed message. Commit only the files this session changed, staged by path. Never commit `.env` or anything with a key in it. Don't commit or push until the owner says yes. Before any push, follow "Keep your copy private" in `AGENTS.md`.

## 5. Close

Print:

```
--- Session closed ---
Done: [2-3 lines]
Next: [the next useful step, from the board]
Board: [which stories and pages got notes, or "Nothing"]
Questions: [stories to propose, unmatched work, or "None"]
Blockers: [open issues, or "None"]
```
