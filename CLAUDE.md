# CLAUDE.md

@AGENTS.md

Claude Code specifics only. `AGENTS.md` (imported above) is the shared instruction file and wins over this file.

## Claude Code

- At the start of a session, read the domain's `AGENTS.md` and `context.md` when the owner names a domain, and open the story you are working on before starting.
- Connect to the board through its connector or MCP server (Notion, Asana or ClickUp), not the browser. Use the browser only when no connector can do the job.
- Read board pages as markdown where the connector offers it. It costs far fewer tokens than raw blocks.
- Close sessions with the `end-session` skill.
- Keep keys in `.env` or outside this folder. MCP servers that need a key should load it from there, never from a config file committed to git.
