---
name: archive-domain
description: Archive a domain that is no longer active. Marks the domain archived on the board, archives its open epics and stories, and moves its folder to domains/_archive/. Deletes nothing, so the history stays searchable. Use when the owner says "archive this domain", "close down a domain", "we've stopped this brand or product line" or "this work has ended".
---

> AI Business OS (solo), created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com).

# Archive domain

Archiving puts a domain away without losing anything. Nothing is deleted, on the board or in the folder.

## 1. Check

1. Confirm which domain, by its name on the board and its folder under `domains/`.
2. List its open epics and stories (anything not done), with titles and statuses.
3. Ask the owner:
   - Is anything still worth carrying over to another domain? If so, which items and where?
   - Is there a closing note to record (why it's archived, final results, where final files live)? Keep it to one or two lines on the domain. Anything longer goes on a context page (or a final story), linked from the closing note.

## 2. Show the plan and get a yes

Show, in a few lines:

- the domain set to archived on the board, with the closing note
- open epics and stories get the status "Archived" (or the board's closest closed status), apart from any being moved
- the folder moving from `domains/<folder-name>/` to `domains/_archive/<folder-name>/`
- the domain's line moving under "Archived domains" in the top-level `AGENTS.md`

Change nothing until the owner says yes. Never delete a page, card, task or file as part of this skill.

"Archive" in this skill always means changing a status field. Never use the board tool's own archive, trash or delete action: in Notion, archiving a page moves it to Trash. If the board has no archived status, stop and ask the owner which status to use.

## 3. Archive

1. On the board: add the dated closing note to the domain, set the domain's status to Archived, move any carried-over items, then set the status of the remaining open epics and stories to Archived. Add "Archived with [owner]'s yes, YYYY-MM-DD" to each.
2. Move the folder: `domains/<folder-name>/` to `domains/_archive/<folder-name>/`. If `domains/_archive/<folder-name>/` already exists, stop and ask the owner for a new name. Never merge into or overwrite it. Add a dated line at the top of its `context.md`: "Archived YYYY-MM-DD. [closing note]".
3. In the top-level `AGENTS.md`, move the domain's line from "Domains" to an "Archived domains" list (create it if missing), with the date.

## 4. Report

Say what was archived and moved, with links. To bring a domain back later, reverse the steps: move the folder back and set the domain active on the board.
