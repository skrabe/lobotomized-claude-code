<!--
name: 'Slash command: exit worktree removed (hook-based)'
description: >-
  Exit-worktree result for a WorktreeCreate-hook worktree whose commit count is
  unknown: worktree removed, with optional discarded-changes and tmux notes.
ccVersion: 2.1.336
variables:
  - SLASH_COMMAND_EXIT_WORKTREE_REMOVED_HOOK_BASED_VAR_0
  - SLASH_COMMAND_EXIT_WORKTREE_REMOVED_HOOK_BASED_VAR_1
  - SLASH_COMMAND_EXIT_WORKTREE_REMOVED_HOOK_BASED_VAR_2
  - SLASH_COMMAND_EXIT_WORKTREE_REMOVED_HOOK_BASED_VAR_3
-->
Worktree removed.${SLASH_COMMAND_EXIT_WORKTREE_REMOVED_HOOK_BASED_VAR_0>0?` ${SLASH_COMMAND_EXIT_WORKTREE_REMOVED_HOOK_BASED_VAR_1?"Any uncommitted":"Uncommitted"} changes were ${SLASH_COMMAND_EXIT_WORKTREE_REMOVED_HOOK_BASED_VAR_2}`:""}${SLASH_COMMAND_EXIT_WORKTREE_REMOVED_HOOK_BASED_VAR_3}
