# Toolkit

A collection of shell aliases, functions, and [Claude Code](https://docs.anthropic.com/en/docs/claude-code) commands I use daily.

## What's included

### Claude Code commands

Custom commands located in `.claude/commands/`:

| Command | Description |
|---------|-------------|
| `babysit <pr>` | Babysit a PR/MR: fix CI failures, triage review comments, draft replies for approval |
| `brainstorm` | Interactive brainstorming sessions for features, components, and architecture |
| `commit-and-push` | Auto-commit all changes and push to the current branch |
| `request-review [urls] [reviewers]` | Draft a short review request for `#students-mr-review`, preview it, and post only after approval |

### Cursor rules

Global rules located in `.cursor/rules/`:

| Rule | Description |
|------|-------------|
| `ship-on-completion` | At the end of a code-change task, commit, push, and open an MR/PR |

### Grok Build rules

Global rules located in `.grok/rules/`:

| Rule | Description |
|------|-------------|
| `work-in-worktree` | Make repo changes in a new worktree under `~/.grok/worktrees/<repo>/<branch>`, following each repo's own rules (same as ym's session prompt) |

### Statuslines

| Tool | Script | Shows |
|------|--------|-------|
| Claude Code | `.claude/statusline.sh` | dir, git branch, model, context bar, 5-hour quota bar |
| Cursor CLI | `.cursor/statusline.sh` | dir, git branch, model (+ MAX / autorun), context bar, monthly spend vs. limit |
| Grok Build | `.cursor/statusline.sh` (shared) | same as Cursor CLI, minus model params / MAX / autorun (Grok doesn't send them) |

The Cursor spend bar reads the CLI's login token from the macOS keychain and caches the result for 5 minutes in `~/.cache/cursor-statusline/`.

### Shell aliases

Defined in `aliases.sh`, loaded automatically via `loader.sh`:

| Alias | Description |
|-------|-------------|
| `cc` | Launch Claude Code |
| `gs` | `git status` |
| `gl` | `git log --pretty=oneline` |
| `gnb` | `git checkout -b` |
| `gwl` | `git worktree list` |
| `ll` | `ls -laG` |
| `tf` | `terraform` |
| `pp` | `ping 8.8.8.8` |
| `cdd` | `cd ~/dev` |
| `cdp` | `cd ~/dev/private` |
| `cdt` | `cd ~/dev/tmp` |

### Shell functions

| Function | Description |
|----------|-------------|
| `nc` | Create a git worktree for a new feature and launch Claude Code |
| `rpr <pr>` | Fetch and merge a PR locally for review |
| `arpr <pr>` | Same as `rpr` but from an alternative remote |
| `fpr` | Finish PR review (reset to HEAD) |
| `cpr` | Clean up local PR branches |
| `ttd <timestamp>` | Convert Unix timestamp to readable date |

### Auto-update

`loader.sh` is sourced from `.zshrc` / `.bashrc` and performs a background `git pull` once every 24 hours to keep the toolkit up to date.

## Installation

```bash
./install.sh
```

This creates symlinks from the commands in this repo to `~/.claude/commands/` (Claude Code) and from `.cursor/skills/*` and `.cursor/rules/*.mdc` to `~/.cursor/skills/` and `~/.cursor/rules/` (Cursor), and from `.grok/rules/*.md` to `~/.grok/rules/` (Grok Build), making them available globally as `/babysit`, `/brainstorm`, `/commit-and-push`, and `/request-review`. If a command or skill already exists, you'll be prompted to replace or skip it.

`install.sh` adds this to both `~/.zshrc` and `~/.bashrc`. To load aliases manually, add this to your `.zshrc` or `.bashrc`:

```bash
source "/path/to/toolkit/loader.sh"
```
