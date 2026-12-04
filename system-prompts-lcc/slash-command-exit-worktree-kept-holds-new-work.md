<!--
name: 'Slash Command: Exit Worktree — Kept, Holds New Work'
description: >-
  Exit-worktree result when removal was refused because the worktree gained new
  work after the check; says where it was kept and to check it before removing
  it.
ccVersion: 2.1.336
variables:
  - SLASH_COMMAND_EXIT_WORKTREE_KEPT_HOLDS_NEW_WORK_VAR_0
  - SLASH_COMMAND_EXIT_WORKTREE_KEPT_HOLDS_NEW_WORK_VAR_1
-->
Worktree kept at ${SLASH_COMMAND_EXIT_WORKTREE_KEPT_HOLDS_NEW_WORK_VAR_0.worktreePath}: it now holds new work. Check it, then remove the worktree.${SLASH_COMMAND_EXIT_WORKTREE_KEPT_HOLDS_NEW_WORK_VAR_1(SLASH_COMMAND_EXIT_WORKTREE_KEPT_HOLDS_NEW_WORK_VAR_0,!1)}
