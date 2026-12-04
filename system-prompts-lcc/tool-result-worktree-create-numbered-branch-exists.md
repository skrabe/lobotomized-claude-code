<!--
name: 'Tool result: worktree create — branch already exists'
description: >-
  Worktree creation error when the branch for the (numbered) worktree name
  already exists; branch left as is.
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_WORKTREE_CREATE_NUMBERED_BRANCH_EXISTS_VAR_0
  - TOOL_RESULT_WORKTREE_CREATE_NUMBERED_BRANCH_EXISTS_VAR_1
  - TOOL_RESULT_WORKTREE_CREATE_NUMBERED_BRANCH_EXISTS_VAR_2
-->
branch "${TOOL_RESULT_WORKTREE_CREATE_NUMBERED_BRANCH_EXISTS_VAR_0}" already exists, so the ${TOOL_RESULT_WORKTREE_CREATE_NUMBERED_BRANCH_EXISTS_VAR_1?"":"numbered "}name "${TOOL_RESULT_WORKTREE_CREATE_NUMBERED_BRANCH_EXISTS_VAR_2}" could not be used. The branch was left as it is. Pass a different worktree name.
