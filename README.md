# dotclaude

Personal Claude Code configuration — workflow modes, global preferences, and slash commands that travel across projects.

## What This Is

A dotfiles-style repo for Claude Code. It defines how I work with AI-assisted development:

- **Global preferences** (`CLAUDE.md`) — standing instructions that apply to every Claude Code session
- **Slash commands** (`commands/`) — reusable workflows invoked with `/command` syntax
- **Templates** (`templates/`) — starter files for bootstrapping new projects with Claude Code

## Structure

```
dotclaude/
  CLAUDE.md                        # global preferences (symlinked to ~/.claude/)
  commands/
    pair.md                        # /pair — pair programming mode
    review.md                      # /review — staff-engineer code review
    plan.md                        # /plan — create or execute a step-by-step plan
  templates/
    project-claude.md              # starter CLAUDE.md for new projects
    sources.yaml.example           # Notion sync manifest template
  install.sh                       # symlinks into ~/.claude/
```

## Install

```bash
git clone git@github.com:<you>/dotclaude.git ~/dotclaude
cd ~/dotclaude
chmod +x install.sh
./install.sh
```

This symlinks `CLAUDE.md` and `commands/` into `~/.claude/` so Claude Code picks them up globally. Run it again after pulling updates — symlinks mean most changes are reflected immediately, but new command files need the symlink directory refreshed.

## Usage

Commands are available in any Claude Code session:

| Command | What it does |
|---------|-------------|
| `/pair` | Pair programming mode — 80% co-implement, 20% teach |
| `/review` | Staff-engineer code review with nit/minor/suggestion prefixes |
| `/plan` | Opens PLAN.md for editing, or executes an existing plan step-by-step |

### Modes

`/pair` and `/review` reshape Claude's behavior for the session. They're not permanent — start a new session to reset.

### Planning workflow

`/plan` supports two flows:

1. **Create a plan**: `/plan` opens your editor with a PLAN.md template
2. **Execute a plan**: `/plan PLAN.md` reads the file and steps through it incrementally, asking for approval before each step

### Per-project setup

Copy `templates/project-claude.md` into a new repo as `.claude/CLAUDE.md` and fill in the project-specific sections. The global CLAUDE.md and project CLAUDE.md merge automatically.

## Customization

Add new commands by creating `.md` files in `commands/`. Claude Code surfaces them as `/filename` (without the extension).

The `$ARGUMENTS` placeholder in command files captures whatever you type after the command name, e.g. `/review --staged` passes `--staged` as the argument.

## Updating

```bash
cd ~/dotclaude
git pull
./install.sh  # only needed if new files were added
```