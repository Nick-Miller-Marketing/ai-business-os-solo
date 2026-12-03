# AI Business OS (solo)

A simple operating system for running your business with AI agents. One board holds the work, one `AGENTS.md` file holds the rules, and Claude Code does the work in this folder.

Built for one person running one or more areas of work: a brand, a product line, a few clients, your own marketing.

Created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com). Free to use under the MIT licence.

## How it works

- **The board** (Notion, Asana or ClickUp) holds your vision, your domains with their definitions of success, and the epics and stories under them. Every story keeps its own dated notes, so any agent can pick it up cold.
- **`AGENTS.md`** tells every agent how to work: what it can do on its own, what it must ask first, how to log work and decisions, and how to keep story pages short.
- **This folder** has one sub-folder per domain, each with its own `AGENTS.md` and `context.md`.
- **Claude Code** reads the rules, opens the story, does the work, and writes back to the board.

```
Vision
  Domains (each with a definition of success)
    Epics
      Stories (with dated notes)
  Context pages (business facts, per domain)
```

A board tool works with this only if it can hold domains, epics and stories in that order.

## What's in the repo

| Path | What it is |
| --- | --- |
| `AGENTS.md` | System-wide rules for every agent. Fill in the `[placeholders]`. |
| `CLAUDE.md` | Claude Code specifics. Imports `AGENTS.md`. |
| `.env.example` | Placeholder keys. Copy to `.env`, which git ignores. |
| `domains/_template/` | Starting files for a new domain (`AGENTS.md`, `CLAUDE.md`, `context.md`). |
| `domains/_archive/` | Where archived domains go. Nothing is deleted. |
| `.claude/skills/setup/` | First-time setup: interviews you, then fills in the board, the domain folders and `AGENTS.md`. |
| `.claude/skills/end-session/` | Closes a session: summary, notes on the board, docs check, commit offer. |
| `.claude/skills/new-domain/` | Adds a domain to the board and creates its folder. |
| `.claude/skills/archive-domain/` | Archives a domain on the board and moves its folder to `domains/_archive/`. |
| `docs/connecting-other-agents.md` | How to bring other agents or bots in safely. |

## Set up with one prompt

Open Claude Code in any folder and paste this. It makes your own private copy of the repo, connects your board, and hands over to `/setup`. Prefer doing it by hand? Use the Quick start below.

```text
Set me up with the AI Business OS (https://github.com/Nick-Miller-Marketing/ai-business-os-solo). Ask me one question at a time, and ask before you create anything or run a command that changes something.

1. Ask whether this is for me alone (solo) or for a team. The team version isn't out yet, so if I say team, tell me that and offer the solo version.
2. Ask which board tool I use: Notion, Asana or ClickUp. For Notion, tell me to duplicate the template first: https://nickmillermarketing.notion.site/AI-Business-OS-Notion-template-42ac345575b481a28f6ac632e7b50a87. For Asana or ClickUp, tell me the board needs places for Domains, Epics and Stories (and Context if I want it), in that order, and wait until I say they're there.
3. Make my own PRIVATE copy of the repo from the template and download it. Ask me for a name (suggest "business-os") and where to put it. If the GitHub CLI (gh) is installed and signed in, use: gh repo create <name> --private --template Nick-Miller-Marketing/ai-business-os-solo --clone. Otherwise walk me through GitHub's "Use this template" button with Private selected, then clone my copy. Never push anything to the public template repo, and never make my copy public.
4. Connect my board tool to Claude Code in my new folder, using the tool's official MCP server. Check the tool's current docs for the right command first. For Notion it is usually: claude mcp add --transport http notion https://mcp.notion.com/mcp. Add it with local scope, run from inside my new folder.
5. Tell me exactly what to do next: open a new Claude Code session in my new folder, sign in to the board through /mcp if asked, make sure the sign-in covers my board's page, then type /setup. Give me the folder's full path and my board link so I can paste them.
```

## Quick start

1. **Get the repo.** On GitHub, click "Use this template" and choose **Private** for your copy, because it will hold your business details. Then clone or download your copy and open the folder in Claude Code.
2. **Set up your board** in Notion, Asana or ClickUp with Vision, Domains, Epics, Stories and Context. On Notion, duplicate the ready-made [AI Business OS Notion template](https://nickmillermarketing.notion.site/AI-Business-OS-Notion-template-42ac345575b481a28f6ac632e7b50a87): the databases come linked, with a sample domain to show what good looks like.
3. **Connect Claude Code to the board** with the board's connector or MCP server. Most sign in through your browser and need no key. If a tool does need a key, keep it in `.env`, never in a committed file.
4. **Fill in `AGENTS.md`.** Replace the `[placeholders]` with your name, business and board links. Or type `/setup`: Claude Code interviews you, then fills in `AGENTS.md`, your vision, your domains and a first epic with a few stories, and creates the domain folders (steps 4 and 5 in one go).
5. **Add your first domain.** Ask Claude Code to "add a domain" (or type `/new-domain`). The skill interviews you and sets up the board card and folder.
6. **Work from stories.** Point Claude Code at a story, let it work, and finish with "end session" (or type `/end-session`).

## Ground rules baked in

- Agents ask before deleting, publishing, sending, spending money or changing billing.
- Secrets never go in the repo, the board or chat.
- Decisions get logged on the board in your own words, the same turn you make them.
- Story pages get trimmed at about 2,500 words. Old notes move, word for word, to archive pages.
- Statuses and new stories need your yes.

## Licence

MIT. See `LICENSE`. Keep the copyright line in copies you share.
