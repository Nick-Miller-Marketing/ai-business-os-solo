---
name: setup
description: First-time setup of the business OS. Interviews the owner one question at a time, then fills in the board (vision, the Infrastructure domain, their own domains with definitions of success, optional context, a first epic and a few stories), creates one folder per domain, and fills in the placeholders in AGENTS.md. Use when the owner says "set up", "setup", "get me started", "first-time setup" or "fill in my board", or has just copied the repo and duplicated the board template. Do NOT use to add one domain to a board that's already set up (that is new-domain).
---

> AI Business OS (solo), created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com).

# Setup

Takes the owner from an empty board to a working one in one session. Ask one question at a time. There is no time limit: go at the owner's pace, and let people who know their answers move faster.

**The board's structure is fixed.** Fill in pages and add rows only. Never add, rename or delete a database, list, field, property or status option. If something seems to need a structure change, stop and tell the owner instead. ClickUp is the exception: setup builds its structure (see "ClickUp layout").

## 1. Connect the board

1. Ask which board tool they use: Notion, Asana or ClickUp.
2. Ask for the link to their own board. Work only on that board; never on the public template or anyone else's copy. A link on nickmillermarketing.notion.site is the public template, not their copy: ask them to duplicate it and send the link to the copy.
3. **Notion:** they should have duplicated the AI Business OS Notion template (link in `README.md`). If not, send them the link and wait for the link to their copy. Check that Claude Code's Notion connector can open that page and its Vision page and Domains, Epics, Stories and Context databases. If it can't: with Notion's hosted connector, ask them to sign in again through `/mcp` and pick the workspace where they duplicated the template; with a Notion API integration, ask them to add the integration under the page's ••• menu > Connections. Then check again.
4. **ClickUp:** check that Claude Code's ClickUp connector is signed in to their workspace; if not, ask them to sign in through `/mcp`. Ask which Space to use, and suggest an empty one. Create a new Space only with their yes. Setup builds everything there (see "ClickUp layout"), so don't ask them to build anything by hand. If they're on the free plan, tell them the Docs setup creates are visible only to them, and a team needs a paid ClickUp plan to share the Vision and Context Docs.
5. **Asana:** ask them to point you to the place they set up for the Vision page, Domains, Epics and Stories (and Context, if they want it), and check that Claude Code's connector can read and write there. If the structure isn't there yet, stop: say what's missing and that the board needs a Vision page, then domains, epics and stories in that order.

Use the board tool's connector, not the browser.

### ClickUp layout

- **Statuses:** the Space uses to do, ready, doing, blocked, done. Show the change as a dry run in step 3, and make it only after the yes. Rename the existing statuses rather than removing them. ClickUp saves status names in lower case and shows them capitalised.
- **Vision:** a Doc called "Vision" at Space level, pinned to the sidebar.
- **Domain:** a Folder. Folders can't hold a description, so each domain gets a Doc "<Domain> - Context" in its Folder. The main page holds a "Definition of success" heading with the definition, then a "Context" heading with one line: "One sub-page per fact, under about 300 words, named 'Topic - Fact'." Each fact is a sub-page.
- **Epic:** a List in its domain's Folder, with its definition of done in the List description under "Done when".
- **Story:** a task in its epic's List, status to do. Its description holds the current-state block and the done-when.
- **Docs:** create them as PERSONAL and pin them to the sidebar. Other settings fail with "Access denied" on the free plan.
- There's no Context database and no sample in ClickUp.

## 2. Interview

Ask these in order, one at a time. Write down the owner's answers in their own words.

1. **About you.** Your name, and what you do in one line.
2. **The business.** Its name, and in a line or two what it sells and to whom.
3. **Vision.** Go through the Vision page's four prompts: what you're building and why; an ordinary great day 12 to 24 months from now; two or three signs you'll know it's working (ideally with numbers); what you won't do. Skip any they don't want to answer yet and leave its prompt in place.
4. **Infrastructure domain.** Every setup has it (folder `domains/infrastructure`): the system itself (this repo, the board, the agents and tools). Offer the suggested definition of success, "An always-optimized system that keeps evolving and improving itself", and ask whether to keep it or change it.
5. **Your domains.** What are the big areas of your work? (A brand, a product line, a client, your own marketing, finance.) For each one:
   - its name, plus a short folder name in lower-case with hyphens (suggest one and confirm it)
   - its definition of success, ideally with a number and a timeframe. Check it serves the vision; if it seems to pull against it, say so.
6. **Context.** For each domain ask: "Anything else an agent should know about this domain?" (offers, customers, voice, key links, anything off-limits). Take whatever they give; don't push for everything. In ClickUp, the answers become fact sub-pages in the domain's Context Doc. In Notion, ask whether they also want the Context database: separate pages for extra facts per domain, useful once a domain has more than fits on its page. Last, ask where they keep files for each domain (a folder or drive link); skipping is fine.
7. **First epic.** Which domain needs attention first, and what is the first body of work there? Get the epic's name and its definition of done.
8. **First stories.** Break that epic into two to four stories, each small enough to finish, each with a one-line done-when. Suggest them from what the owner said and let them edit.
9. **The sample (Notion only).** The Notion template ships with a sample (the Newsletter domain, one epic and two stories). Ask whether to keep it for reference or delete it once their own rows are in.

## 3. Show the plan and get a yes

Show, in a short list:

- the Vision page text
- each domain (Infrastructure first) with its definition of success and status "Active"
- each domain's context, and whether it goes on the domain page or in Context database pages
- the first epic, with its domain, definition of done and status "Planned", and its stories, each with its epic, domain and done-when, status "To do"
- one folder per domain: `domains/<folder-name>/` with `AGENTS.md`, `CLAUDE.md` and `context.md`
- the placeholders to fill in the top-level `AGENTS.md`
- what happens to the sample: kept, or deleted (deleting needs this yes)

For ClickUp, show the "ClickUp layout" with the owner's names instead, plus the status dry run. The "Active" and "Planned" statuses are Notion only, because ClickUp Folders and Lists have no status.

Create nothing until the owner says yes. A yes covers only what was shown.

## 4. Create

**ClickUp:** instead of items 1 to 5, build the "ClickUp layout" in this order: statuses, Vision Doc, each domain's Folder and Context Doc with its fact sub-pages, the epic List, the story tasks. Write "Created with [owner]'s yes, YYYY-MM-DD" on each Context Doc's main page, the List description and each task. Items 6 and 7 are the same for every tool.

1. **Vision:** replace the bracketed prompts on the Vision page with the owner's answers. Leave any prompt they skipped. If none are left, remove the intro line that says to replace the prompts in brackets.
2. **Domains:** each domain page follows the layout of the Infrastructure and sample pages: a "Definition of success" heading, then a "Context" heading.
   - Infrastructure already exists. Under its "Definition of success" heading, put the owner's version if they changed it; if they kept it, remove only the "(Suggested. Change it to fit you.)" note. Then add "Set up with [owner]'s yes, YYYY-MM-DD" at the end of the page.
   - Add a row for each other domain, Status "Active", with its definition of success and its context under those headings, and "Created with [owner]'s yes, YYYY-MM-DD".
3. **Context database:** if they want it, add one page per domain with Status "Current", linked to its domain, holding the context answers that don't fit on the domain page, and link to it from the domain page. If they don't want it, leave it empty and tell them they can delete it themselves; nothing else depends on it. Never delete it for them.
4. **Epic and stories:** follow the layout of the sample epic and stories. Add the epic (linked to its domain, Status "Planned", its definition of done under a "Done when" heading) and its stories (linked to the epic and the domain, Status "To do", done-when in the page body). Start each story with a short current-state block: not started, next step, no blockers. Write "Created with [owner]'s yes, YYYY-MM-DD" in each.
5. **Sample:** delete the sample domain, epic and stories only if the owner said yes to that in step 3.
6. **Folders:** for each domain, Infrastructure included, copy `domains/_template/` to `domains/<folder-name>/`. Fill in its `AGENTS.md` (domain name, link to the domain's page, and the context link: the domain's Context page, or the domain page itself if they don't use the Context database) and `context.md` (the same context link, and the files location from the interview, or "None yet." if they skipped it). Under "Rules for this domain", add any rule the owner gave for that domain (for example from its off-limits answer). If there are none, write "None yet." under the heading instead of leaving it empty. In `context.md`, replace the example note with "YYYY-MM-DD Set up with the setup skill." Leave its `CLAUDE.md` as it is.
7. **`AGENTS.md`:** fill in "Who this is for" (owner, business, board tool and the links to the board, Domains, Epics, Stories and Context, and the Vision page; write "None" for Context if they don't use one). Replace the placeholder line under "Domains" with one line per domain: name (`domains/<folder-name>`) - one line.

If a step fails, stop, say what was and wasn't created, and don't retry anything that could make duplicates.

## 5. Check

Open the board and confirm: the Vision page is filled in, every domain has a definition of success, the epic and stories link to the right domain and epic, and the stories show on the board under To do. For ClickUp: the Vision Doc, each Context Doc with a definition of success, the epic List and the story tasks under "to do" are all there. Confirm every folder exists and no `[placeholder]` is left in the top-level `AGENTS.md` or the new domain folders, except ones the owner chose to skip. Report anything that doesn't match.

## 6. Report and close

1. List what was created, with links, and any placeholders or vision prompts left for later.
2. Suggest the next step: the first story, as a clickable link to its page, to start work on, then close the session with `end-session`.
3. Offer to commit the new folders and `AGENTS.md` (show the files first; commit only with the owner's yes). If the folder isn't a git repo (for example it came from a ZIP), skip this and say so. Before any push, follow "Keep your copy private" in `AGENTS.md`.
4. Ask: "How did setup go?" Point them to [Nick Miller Marketing](https://nickmillermarketing.com) to leave feedback or get in touch.
