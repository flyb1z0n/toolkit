# Work in a worktree

If a task needs changes in a git repository, don't edit its checkout. First create a worktree on a new branch at
`~/.grok/worktrees/<repo>/<branch>` (`git -C <repository> worktree add -b <branch> ~/.grok/worktrees/<repo>/<branch>`)
and make all the changes there. Base the branch on the up-to-date default branch (`git fetch` first, then add
`origin/<default-branch>` as the start point) unless the task builds on another branch. If the session already runs
in a linked worktree (for example one started with `grok -w`), work there instead of making another.

Skip this for questions, investigations and other tasks that change no files.

## Repository rules

When you run outside a repository (for example from `~/dev`), its own rules and skills aren't loaded. Before changing
a repository, read whichever of its `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/`, `.cursor/skills/` and
`.claude/skills/` exist, and follow them for the rest of the task, including steps they require before committing,
pushing or opening a PR. Do this again for every other repository you change.
