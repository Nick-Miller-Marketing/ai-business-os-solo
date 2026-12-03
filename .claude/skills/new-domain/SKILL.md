---
name: new-domain
description: Add a new domain to the business OS - a new brand, product line, client, offer or area of work. Creates the domain on the board with its definition of success, creates the matching folder with its AGENTS.md and context.md, and gathers its context. Use when the owner says "add a domain", "new domain", "set up a new brand", "onboard a new client" or "start a new area".
---

> AI Business OS (solo), created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com).

# New domain

A domain is any big area of work with its own definition of success: a brand, a product line, a client, your own marketing, finance. Ask one question at a time.

## 1. Interview

1. **Name.** What should the domain be called? Suggest a short folder name in lower-case with hyphens (for example `spring-launch` or `acme-co`) and confirm it.
2. **Definition of success.** What does success look like for this domain, ideally with a number and a timeframe? Check it serves the vision; if it seems to pull against it, say so.
3. **Context.** What should any agent know before working here? Ask about: what it sells or does, who it's for, voice and tone, key links (site, accounts), and anything off-limits. Then ask where files for this domain are kept (a folder or drive link); skipping is fine. Take whatever the owner has; don't push for everything.
4. **First epic (optional).** Is there a first body of work to put on the board now?

## 2. Show the plan and get a yes

Show, in a few lines:

- the domain card (name, definition of success, status "Active"), and the first epic's status "Planned" if there is one
- the folder `domains/<folder-name>/` with `AGENTS.md`, `CLAUDE.md` and `context.md`
- any context pages and the first epic, if given

Create nothing until the owner says yes. A yes covers only what was shown.

## 3. Create

1. On the board: create the domain, plus context pages and the first epic if they were in the yes, using the same layout and statuses as the `setup` skill (step 4, items 2 to 4): domain Status "Active" with "Definition of success" and "Context" headings; epic Status "Planned" with a "Done when" heading. Write "Created with [owner]'s yes, YYYY-MM-DD" in each.
2. Copy `domains/_template/` (`AGENTS.md`, `CLAUDE.md`, `context.md`) to `domains/<folder-name>/` and fill it in the same way as the `setup` skill (step 4, item 6), including "None yet." for empty rules or file locations, except that the note in `context.md` reads "YYYY-MM-DD Created with the new-domain skill." Leave `CLAUDE.md` as it is.
3. Add the domain's line under "Domains" in the top-level `AGENTS.md` (replace the placeholder line if it is still there).

## 4. Report

Say what was created, with links, and suggest the next step (usually: break the first epic into a few stories).
