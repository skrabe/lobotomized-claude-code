<!--
name: 'Tool Description: Bash Linux sandbox placeholder files guidance'
description: >-
  Guidance warning the model about read-only/empty placeholder files created by
  the Linux sandbox at protected paths and how to avoid staging or committing
  them in git.
ccVersion: 2.1.340
-->
On Linux, while any sandboxed command runs (background ones included), the sandbox puts placeholders at protected names missing from the directory this session started in, the current directory or the folders between them (some also in directories added to the session), such as `.mcp.json`, `.bashrc`, `.vscode` and `.claude/settings.json`. They appear as `/dev/null`, empty read-only files or empty folders, so `git add -A` fails ("can only add regular files") or stages them. Stage changed files by name. If a placeholder is staged but not committed, unstage it with `git reset -- NAME`. Never stage, commit, delete, move, git-ignore or force past a placeholder (`git checkout -f`, `git clean`, `git stash -u`); if git says one is in the way, tell the user. If a commit already includes them, tell the user. If the user asks you to fix it, `git rm --cached` them, then amend if that commit is the last and not pushed, otherwise make a new commit. One with content is the user's file.
