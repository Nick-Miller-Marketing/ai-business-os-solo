# Setting up with ClickUp

> AI Kanban OS (solo), created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com).

This guide is for owners who run their work in ClickUp. Claude Code builds the whole board for you in one ClickUp Space: you answer questions, it creates the Folders, Lists, tasks and Docs. You don't build anything by hand.

## What you need

- A ClickUp account. The free plan works.
- Claude Code, installed and signed in.
- Your own private copy of this repo. The one-prompt setup in `README.md` makes it for you.

**Sharing the Docs with a team.** Setup creates the Vision and Context Docs as private, so at first only you can see them. To share one with your team, open it, tap Share, then Share entire Doc, and set Access Level to Entire Workspace. This works on the free plan. Everything else (Folders, Lists, tasks) is shared as normal.

## 1. Connect ClickUp to Claude Code

In a terminal, inside your copy of the repo, run:

```text
claude mcp add --transport http clickup https://mcp.clickup.com/mcp
```

This is ClickUp's official connector. It's added for this folder only. Then start Claude Code in the folder, type `/mcp`, pick **clickup** and sign in. Choose the ClickUp workspace you want to use.

No API key is stored: you sign in through ClickUp.

## 2. Run setup

Type `/setup` in Claude Code and say you use ClickUp. Setup then:

1. Checks the connector is signed in to your workspace.
2. Asks which Space to use. An empty Space is best. It creates a new one only if you say yes.
3. Interviews you, one question at a time: you, your business, your vision, your domains (the big areas of your work) and their definitions of success, a few facts per domain, your first epic and its stories.
4. Shows you the full plan, including the status change, and waits for your yes.
5. Builds the board, checks it, and creates one folder per domain in your repo.

Take your time with the interview. You can skip any vision question and come back to it later.

## What setup builds

| ClickUp | Holds |
| --- | --- |
| Space statuses | to do, ready, in progress, blocked, done |
| "Vision" Doc, at Space level | Your vision |
| One Folder per domain | Everything for that domain, Infrastructure included |
| "<Domain> - Context" Doc in each Folder | The domain's definition of success at the top, then one sub-page per fact |
| One List per epic, in its domain's Folder | The epic's definition of done in the List description |
| One task per story, in its epic's List | A short current-state block and the done-when |

A few things that look odd but are on purpose:

- **Status names show in lower case in some places.** ClickUp saves them that way and shows them capitalised on the board.
- **The definition of success sits in the Context Doc, not on the Folder.** ClickUp Folders can't hold a description.
- **Each fact gets its own short sub-page** (under about 300 words, named "Topic - Fact", for example "Customers - Who they are"). Short pages cost agents far fewer tokens to read than one long document. When a fact grows, split it.
- **The Docs are pinned to the sidebar** so you can find them quickly.

## After setup

- Open your first story and start work on it. Setup gives you the link.
- Your agent moves tasks through to do, ready, in progress, blocked and done when the criteria in `AGENTS.md` are met.
- Add new facts as new sub-pages in the domain's Context Doc.
- Close each working session with `end-session` in Claude Code, so notes land on the stories you worked on.

## If something goes wrong

- **Claude Code can't see your workspace.** Type `/mcp`, pick clickup, and sign in again. Make sure you chose the right workspace.
- **"Access denied" when Docs are created.** On the free plan, Docs can only be created as personal Docs. Setup already does this; if you see the error, tell Claude Code, and it will stop and report what was and wasn't created.
- **Setup stopped halfway.** It tells you what was created. Don't run it again straight away (that could make duplicates): ask Claude Code to finish from where it stopped.

## Feedback

Tell us how setup went at [Nick Miller Marketing](https://nickmillermarketing.com).
