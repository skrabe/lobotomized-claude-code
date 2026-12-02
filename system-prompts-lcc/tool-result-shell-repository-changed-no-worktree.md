<!--
name: 'Tool Result: Shell repository no longer matches'
description: >-
  Tells Claude the shell's folder no longer belongs to the repository the
  session read, and to tell the user
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_SHELL_REPOSITORY_CHANGED_NO_WORKTREE_VAR_0
  - TOOL_RESULT_SHELL_REPOSITORY_CHANGED_NO_WORKTREE_VAR_1
  - TOOL_RESULT_SHELL_REPOSITORY_CHANGED_NO_WORKTREE_VAR_2
-->
The shell is in ${TOOL_RESULT_SHELL_REPOSITORY_CHANGED_NO_WORKTREE_VAR_0(TOOL_RESULT_SHELL_REPOSITORY_CHANGED_NO_WORKTREE_VAR_1)}, which no longer belongs to the repository that this session read for it, so ${TOOL_RESULT_SHELL_REPOSITORY_CHANGED_NO_WORKTREE_VAR_2}. Tell the user. They can start a new session there.
