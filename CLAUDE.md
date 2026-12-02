# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a personal developer toolkit: shell aliases/functions (`aliases.sh`), a shell loader (`loader.sh`), Claude Code custom commands (`.claude/commands/`), a custom statusline (`.claude/statusline.sh`), and an installer (`install.sh`).

There is no build system, test suite, or package manager. All files are plain shell scripts.

## Installation

```bash
./install.sh
```

Creates symlinks from `.claude/commands/*.md` → `~/.claude/commands/` and `.claude/statusline.sh` → `~/.claude/statusline.sh`, updates `~/.claude/settings.json` for the statusline, does the same for `.cursor/statusline.sh` → `~/.cursor/statusline.sh` and `~/.cursor/cli-config.json`, links that same script to `~/.grok/statusline.sh` (or `$GROK_HOME/statusline.sh`) and writes the `[ui.status_line]` table in `~/.grok/config.toml`, symlinks `.grok/rules/*.md` → `~/.grok/rules/`, and appends a `source` line for `loader.sh` to both `~/.zshrc` and `~/.bashrc`.

To load aliases manually, add to `.zshrc` or `.bashrc`:
```bash
source "/path/to/toolkit/loader.sh"
```

## Architecture

### loader.sh
Sourced by `.zshrc` / `.bashrc` on every shell open. Does two things:
1. Background `git pull` once every 24 hours (tracked via `.toolkit_last_update` timestamp file)
2. Sources `aliases.sh`

### aliases.sh
All shell aliases and functions. Key functions:
- `nc` — creates a git worktree in the parent directory (`../projectname_feature_<id>`), then launches `claude` in it
- `rpr <mr_number_or_url>` — fetches a GitLab MR or GitHub PR (supports bare number, GitLab `merge_requests/N` URLs, or GitHub `pull/N` URLs, including `/changes` and `/commits` suffixes) and squash-merges it locally for review; uses `get_base_branch` to detect `main` vs `master`
- `arpr` — same as `rpr` but fetches from the `grc` remote instead of `origin`
- `fpr` — `git reset --hard HEAD` to discard review changes
- `cpr` — deletes all local `PR-*` branches

### .claude/commands/
Custom slash commands available in Claude Code (globally after install). `install.sh` symlinks every
`*.md` in this directory, so adding a new command file is all that's needed — no installer change.
- `babysit.md` — takes a PR/MR URL or number; investigates and fixes CI failures, triages review comments, and drafts concise replies that must be explicitly approved before posting. Never posts, resolves threads, or merges on its own
- `brainstorm.md` — interactive design/brainstorming workflow; saves output to `docs/plans/YYYY-MM-DD-<topic>-design.md`
- `commit-and-push.md` — auto-commits and pushes; uses Conventional Commits; never commits directly to `main`/`master`; ends by proposing a PR/MR title and description
- `request-review.md` — drafts a review request (`PTAL: <link>`, a summary of at most 8 words, and a `cc:` line with mentions) for Slack `#students-mr-review`, always shows a preview, and posts only after an explicit "Send it"

### .cursor/skills/
Cursor Agent Skills — the same workflows as `.claude/commands/`, in `SKILL.md` format
(`babysit/`, `brainstorm/`, `commit-and-push/`, `request-review/`). `install.sh` symlinks each skill directory into
`~/.cursor/skills/`. When changing a command, update its `.cursor/skills/<name>/SKILL.md` twin too.

### .cursor/rules/
Global Cursor rules (`*.mdc`). `install.sh` symlinks each one into `~/.cursor/rules/`, so they apply in every project.
- `ship-on-completion.mdc` — always applied; after a task that changes code, verify, branch off the default branch, commit, push, and open an MR/PR (GitLab via `glab`, GitHub via `gh`)

### .grok/rules/
Global Grok Build rules (`*.md`; Grok doesn't load `.mdc`). `install.sh` symlinks each one into `~/.grok/rules/`
(or `$GROK_HOME/rules/`), which Grok loads in every project.
- `work-in-worktree.md` — make repo changes in a new worktree at `~/.grok/worktrees/<repo>/<branch>`, never in the
  checkout, and read each changed repo's own rules and skills first. Mirrors the prompt ym appends to every session
  (`worktreePrompt` in ym's `src/core/folders.ts`), which uses `~/.ym/worktrees/` instead

### .claude/statusline.sh
Claude Code statusline script. Reads JSON from stdin and outputs: directory name, git branch (with dirty indicator), model name, and a color-coded context window progress bar.

### .cursor/statusline.sh
Cursor CLI twin of the Claude statusline (symlinked to `~/.cursor/statusline.sh`, wired up via `statusLine` in
`~/.cursor/cli-config.json`). Same layout, plus model params / MAX / autorun / worktree. Instead of the Claude
5-hour quota (not in the Cursor payload), it shows monthly team spend vs. per-user limit, fetched from
`DashboardService/GetTeamSpend` with the CLI's token (keychain `cursor-access-token` on macOS,
`~/.config/cursor/auth.json` on Linux). The result is
cached in `~/.cache/cursor-statusline/quota.json` and refreshed in a detached background job at most every 5 min,
because the CLI kills the script on every update and times it out after 2s. When changing shared layout, update
both statusline scripts.

Grok Build uses this same script (symlinked to `~/.grok/statusline.sh`, wired up via `[ui.status_line]` in
`~/.grok/config.toml`). Grok's stdin JSON has `model.display_name`, `workspace.current_dir`, `cwd`, and
`context_window.used_percentage`, but not `model.param_summary`, `model.max_mode`, `autorun`, or `worktree`, so keep
those optional (`// default`) in the script.

## Commit style

Use Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, etc.). See `.claude/commands/commit-and-push.md` for full spec.
