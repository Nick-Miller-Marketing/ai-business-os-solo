# AI Kanban OS (solo)

A simple operating system for running your business with AI agents. One board holds the work, one `AGENTS.md` file holds the rules, and Claude Code does the work in this folder.

Why "Kanban": the whole framework is built on a Kanban board. Take the Kanban out and the rest is pretty much useless; it's the one thing tying everything together.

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
| `docs/claude-desktop.md` | Copy-paste preferences and project instructions for the Claude desktop or web app. |

## What you need

- **A Claude plan that includes Claude Code**, with Claude Code installed on your computer ([how to install it](https://code.claude.com/docs/en/quickstart)).
- **A GitHub account.** A free one is fine. Your copy of the repo lives there, private.
- **A Notion, Asana or ClickUp account** for your board. Asana needs the Advanced plan or above (its free trial starts on Advanced). Tool-specific notes: [docs/asana-setup.md](docs/asana-setup.md), [docs/clickup-setup.md](docs/clickup-setup.md).

That's all. The setup prompt below does the rest.

## Set up with one prompt

Open Claude Code in an empty folder and paste this. It makes your own private copy of the repo, connects your board, and hands over to `/setup`. Prefer doing it by hand? Use the Quick start below.

```text
Set me up with the AI Kanban OS (https://github.com/Nick-Miller-Marketing/ai-kanban-os-solo). Ask me one question at a time, and ask before you create anything or run a command that changes something.

1. Ask whether this is for me alone (solo) or for a team. If I say team, stop and send me to the team version instead, which has its own setup prompt: https://github.com/Nick-Miller-Marketing/ai-kanban-os-team
2. Ask which board tool I use: Notion, Asana or ClickUp. For Notion, tell me to duplicate the template first: https://nickmillermarketing.notion.site/AI-Business-OS-Notion-template-42ac345575b481a28f6ac632e7b50a87. For ClickUp, tell me /setup builds the board for me in a Space I pick, so I only need my workspace link. For Asana, tell me I need the Advanced plan or above (Asana's free trial starts on Advanced) and that /setup builds the board for me, so I only need my workspace link; /setup will also ask me for an Asana personal access token, which I save in a file myself, never in the chat. Either way, wait until I paste the link to MY OWN board or workspace, and keep it for step 5.
3. Make my own PRIVATE copy of the repo from the template. Ask me for a name (suggest "business-os") and where to put it.
   - Best way: the GitHub CLI (gh). If it isn't installed or signed in, offer to walk me through installing it and running gh auth login. Then use: gh repo create <name> --private --template Nick-Miller-Marketing/ai-kanban-os-solo --clone.
   - If I'd rather not use gh: walk me through GitHub's "Use this template" button with Private selected, then Code > Download ZIP on MY copy, and unzip it where I chose.
   - Never clone, download or fork the public template itself (forks of public repos are public), and never make my copy public. Once it exists, check it is private (gh repo view --json visibility, or ask me to look on GitHub) and stop if it isn't.
4. Connect my board tool to Claude Code in my new folder, using the tool's official MCP server. From inside my new folder, run claude mcp list first; if a connector for my board tool is already there, skip this step. Otherwise check the tool's current docs for the right command. For Notion it is usually: claude mcp add --transport http notion https://mcp.notion.com/mcp (local scope, the default). For ClickUp or Asana, follow docs/clickup-setup.md or docs/asana-setup.md in my new folder (Asana needs an MCP app registered first).
5. Tell me exactly what to do next: open a new Claude Code session in my new folder, sign in to the board through /mcp if asked (choose the workspace or account where my board lives), then type /setup. Give me the folder's full path and my board link so I can paste them.
```

## Quick start

1. **Get the repo.** On GitHub, click "Use this template" and choose **Private** for your copy, because it will hold your business details. Don't use Fork (forks of public repos are public), and never switch your copy to Public later: that would publish its whole history. Then clone or download your copy and open the folder in Claude Code.
2. **Set up your board.** On Notion, duplicate the ready-made [AI Kanban OS Notion template](https://nickmillermarketing.notion.site/AI-Business-OS-Notion-template-42ac345575b481a28f6ac632e7b50a87): the databases come linked, with a sample domain to show what good looks like. On ClickUp or Asana, skip this step: `/setup` builds the board for you (guides: [docs/clickup-setup.md](docs/clickup-setup.md), [docs/asana-setup.md](docs/asana-setup.md)).
3. **Connect Claude Code to the board** with the board's connector or MCP server. Most sign in through your browser and need no key. If a tool does need a key, keep it in `.env`, never in a committed file.
4. **Fill in `AGENTS.md`.** Replace the `[placeholders]` with your name, business and board links. Or type `/setup`: Claude Code interviews you, then fills in `AGENTS.md`, your vision, your domains and a first epic with a few stories, and creates the domain folders (steps 4 and 5 in one go).
5. **Add your first domain.** Ask Claude Code to "add a domain" (or type `/new-domain`). The skill interviews you and sets up the board card and folder.
6. **Work from stories.** Point Claude Code at a story, let it work, and finish with "end session" (or type `/end-session`).

## After setup

1. **Start on your first story.** `/setup` ends with a link to it. Open Claude Code in your folder and say "work on" followed by the story link.
2. **End every session with `/end-session`.** It adds notes to the stories you worked on and offers to commit, so the next session picks up where you left off.
3. **Add or retire domains** with `/new-domain` and `/archive-domain`. Nothing is ever deleted.
4. **Also use the Claude desktop or web app?** Copy the preferences and project instructions in [docs/claude-desktop.md](docs/claude-desktop.md), so chats there follow the same rules.
5. **Bringing in other agents?** Follow [docs/connecting-other-agents.md](docs/connecting-other-agents.md).

### Big files

Keep images, videos, PDFs and spreadsheets wherever you already store files, for example Google Drive, not in this repo. For housekeeping, give each domain its own folder there, named like the domain on your board, and link to the file from the story or context page that uses it.

## Ground rules baked in

- Agents ask before deleting, publishing, sending, spending money or changing billing.
- Secrets never go in the repo, the board or chat.
- Decisions get logged on the board in your own words, the same turn you make them.
- Notes live on stories and context pages only. Domain pages keep their definition of success and essentials; epic pages keep their outcome and link out to notes.
- Story and context pages get trimmed at about 2,500 words. Old notes move, word for word, to archive pages. Facts that are still true stay put.
- No sign-offs: agents move stories against written criteria (Ready: an epic, a clear done-when, a reason it helps the epic; Done: every done-when item met, with proof). New epics and domains need your yes.

## Licence

MIT. See `LICENSE`. Keep the copyright line in copies you share.
