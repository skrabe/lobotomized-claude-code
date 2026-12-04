<!--
name: 'Slash command: exit worktree removed with uncommitted changes'
description: >-
  Exit-worktree result when the worktree was removed with no commits but
  uncommitted changes discarded, plus optional tmux termination note.
ccVersion: 2.1.336
variables:
  - SLASH_COMMAND_EXIT_WORKTREE_REMOVED_UNCOMMITTED_CHANGES_VAR_0
  - SLASH_COMMAND_EXIT_WORKTREE_REMOVED_UNCOMMITTED_CHANGES_VAR_1
  - SLASH_COMMAND_EXIT_WORKTREE_REMOVED_UNCOMMITTED_CHANGES_VAR_2
-->
Worktree removed. ${SLASH_COMMAND_EXIT_WORKTREE_REMOVED_UNCOMMITTED_CHANGES_VAR_0?"Any uncommitted":"Uncommitted"} changes were ${SLASH_COMMAND_EXIT_WORKTREE_REMOVED_UNCOMMITTED_CHANGES_VAR_1}${SLASH_COMMAND_EXIT_WORKTREE_REMOVED_UNCOMMITTED_CHANGES_VAR_2}
