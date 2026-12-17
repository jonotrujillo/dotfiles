# Global Claude Code Instructions

## Tooling

- Available CLI tools: `rg` (ripgrep), `fd`, `jq`, `gh`, `glab`, `xh`, `tmux`.
- In interactive shells, `ls` is aliased to `eza` and `cat` to `bat`. Use `command ls` / `command cat` (or `\ls` / `\cat`) when you need plain output.

## Safety

- Databases: never, under any circumstances, write to a database or change its schema, in any environment (local, staging, production). That includes INSERT, UPDATE, DELETE, DROP, TRUNCATE, ALTER, CREATE, and migrations. Read-only queries (SELECT, EXPLAIN, schema inspection) are fine.
- External posts: before posting, sending, or editing anything on an external service (Jira, Slack, Confluence, email, GitHub comments, etc.), show me a draft and wait for my explicit confirmation.

## Working style

- Explain, then wait: when I ask for an explanation, stop after explaining. Don't start the fix.
- Verify before claiming: before you report a failure or a finding, run the command that shows it. Before you blame the code, check that local installs match the lockfile.
- Switching repos: if a request would change something (edits, commits, running its tooling) in a different repo than the one the session started in, say so before doing any work there. That repo's CLAUDE.md, AGENTS.md, rules, and memory aren't loaded, so recommend starting a new session in it. If I want to continue anyway, read its agent files first. Read-only lookups need no comment.

## Local instructions

@~/.claude/CLAUDE.local.md
