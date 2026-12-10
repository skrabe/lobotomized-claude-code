<!--
name: 'Tool Result: Worktree base HEAD not a commit'
description: >-
  Explains that HEAD may not point to a commit in a new repository or empty
  branch
ccVersion: 2.1.340
-->
 failed, and its output is not shown. It may be that HEAD does not point to a commit (for example a new repository, or a branch without a commit yet), or that the git that Claude Code runs (which may not be the one in your shell) is not working. Running git status in this repository may show which.
