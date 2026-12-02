<!--
name: 'Tool Result: Shell outside working folders'
description: >-
  Tells Claude the shell sits outside the session's working folders so the
  action was not done, and to tell the user
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_SHELL_OUTSIDE_WORKING_FOLDERS_NO_WORKTREE_VAR_0
  - TOOL_RESULT_SHELL_OUTSIDE_WORKING_FOLDERS_NO_WORKTREE_VAR_1
  - TOOL_RESULT_SHELL_OUTSIDE_WORKING_FOLDERS_NO_WORKTREE_VAR_2
-->
The shell is in ${TOOL_RESULT_SHELL_OUTSIDE_WORKING_FOLDERS_NO_WORKTREE_VAR_0(TOOL_RESULT_SHELL_OUTSIDE_WORKING_FOLDERS_NO_WORKTREE_VAR_1)}, outside this session's working folders, so ${TOOL_RESULT_SHELL_OUTSIDE_WORKING_FOLDERS_NO_WORKTREE_VAR_2}. Tell the user. They can start a session in the folder they want, or run /cd to it.
