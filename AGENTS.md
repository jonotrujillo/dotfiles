# Dotfiles

## Cheatsheet

See @CHEATSHEET.md for a reference of aliases, functions, and keybindings set up by this repo. Keep it up to date whenever an alias, function, or keybinding is added, changed, or removed.

## Commits

Use `<area>: <lowercase imperative summary>` for the subject, e.g. `zsh: add tool integrations and aliases` or `docs: add README`. The area is the top-level package or folder touched (`git`, `zsh`, `vim`, `ghostty`, `starship`, `agents`, `brew`, `scripts`, `docs`). Keep the subject short, with no trailing period, and add a body only when the change needs explaining.

## Global agent instructions

The global Claude Code instructions live in the `agents/` package (`agents/.claude/CLAUDE.md`, linked as `~/.claude/CLAUDE.md`). Its tooling facts line must stay in sync with this repo. Update it whenever an agent-usable CLI tool (not an interactive one like `fzf` or `lazygit`) is added or removed, or an alias that replaces a standard command changes.
