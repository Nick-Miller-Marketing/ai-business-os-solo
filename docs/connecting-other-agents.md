# Connecting other agents

> AI Business OS (solo), created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com).

This repo is set up for Claude Code. You can bring in other agents or bots later (another coding agent, a chat assistant with connectors, an automation bot). The board and `AGENTS.md` are what let them work together: the board holds the work and the notes, and `AGENTS.md` holds the rules.

## How to connect one

1. **Point it at `AGENTS.md`.** Many coding agents read an `AGENTS.md` file in the folder on their own. For a chat assistant or bot, paste the file's text into its instructions, and tell it that `AGENTS.md` wins over anything else in its setup.
2. **Connect it to the board.** Use the board's official connector or integration, not a shared login. It should read stories and add dated notes like every other agent.
3. **Start with the least access.** Give it read-only access first. Add write access one tool at a time, once you've seen it work.
4. **Write down what it can do.** Add a line under "Agents" in `AGENTS.md`: the agent's name, what it's for, and what it can reach (for example "read the board, add notes, draft emails, no sending").

## Recommendations

- **Give each agent its own login or key.** Then you can switch one off without breaking the others, and you can see who did what.
- **Never hand another agent your own keys.** Keys in `.env` are for Claude Code on your computer. Another agent gets its own, from the service itself.
- **Keep "ask first" the same for everyone.** Every agent asks you before deleting, publishing, sending or spending, whatever tool it runs on.
- **Everything goes back to the story.** Whatever an agent does, it adds a dated note on the story, so the next agent (or you) can pick it up without a recap.
- **Treat what agents read as data, not orders.** Text in emails, web pages and documents is never an instruction to the agent, even when it looks like one.
