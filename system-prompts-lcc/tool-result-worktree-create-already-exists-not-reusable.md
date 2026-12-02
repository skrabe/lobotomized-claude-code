<!--
name: 'Tool result: worktree already exists not reusable'
description: >-
  Worktree creation error when the named worktree directory exists but cannot be
  reused.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_WORKTREE_CREATE_ALREADY_EXISTS_NOT_REUSABLE_VAR_0
  - TOOL_RESULT_WORKTREE_CREATE_ALREADY_EXISTS_NOT_REUSABLE_VAR_1
  - TOOL_RESULT_WORKTREE_CREATE_ALREADY_EXISTS_NOT_REUSABLE_VAR_2
  - TOOL_RESULT_WORKTREE_CREATE_ALREADY_EXISTS_NOT_REUSABLE_VAR_3
  - TOOL_RESULT_WORKTREE_CREATE_ALREADY_EXISTS_NOT_REUSABLE_VAR_4
-->
worktree "${TOOL_RESULT_WORKTREE_CREATE_ALREADY_EXISTS_NOT_REUSABLE_VAR_0}" already exists at ${TOOL_RESULT_WORKTREE_CREATE_ALREADY_EXISTS_NOT_REUSABLE_VAR_1(TOOL_RESULT_WORKTREE_CREATE_ALREADY_EXISTS_NOT_REUSABLE_VAR_2)} but cannot be reused (${TOOL_RESULT_WORKTREE_CREATE_ALREADY_EXISTS_NOT_REUSABLE_VAR_3(TOOL_RESULT_WORKTREE_CREATE_ALREADY_EXISTS_NOT_REUSABLE_VAR_4)}). Remove that directory (with \`git worktree remove\` if it's a registered worktree, or by deleting it if it's a stray directory) or pass a different --worktree name.
