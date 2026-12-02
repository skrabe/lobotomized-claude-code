<!--
name: 'Tool Result: Entered worktree'
description: >-
  Confirms EnterWorktree moved this agent's working directory into the worktree
  and left the previous directory untouched
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_ENTERED_WORKTREE_VAR_0
  - TOOL_RESULT_ENTERED_WORKTREE_VAR_1
  - TOOL_RESULT_ENTERED_WORKTREE_VAR_2
  - TOOL_RESULT_ENTERED_WORKTREE_VAR_3
-->
Entered worktree at ${TOOL_RESULT_ENTERED_WORKTREE_VAR_0(TOOL_RESULT_ENTERED_WORKTREE_VAR_1.worktreePath)}${TOOL_RESULT_ENTERED_WORKTREE_VAR_2}. This agent's working directory ${TOOL_RESULT_ENTERED_WORKTREE_VAR_3?"now points at the worktree, and this call added no sandbox write grant for it":"and write access now point at the worktree"}; the previous directory was left untouched.
