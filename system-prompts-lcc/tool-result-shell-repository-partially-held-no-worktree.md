<!--
name: 'Tool Result: Shell repository partially held, no worktree'
description: >-
  Tells Claude no worktree was made because the session holds only part of the
  repository, and to tell the user
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_SHELL_REPOSITORY_PARTIALLY_HELD_NO_WORKTREE_VAR_0
  - TOOL_RESULT_SHELL_REPOSITORY_PARTIALLY_HELD_NO_WORKTREE_VAR_1
-->
The shell is in the repository ${TOOL_RESULT_SHELL_REPOSITORY_PARTIALLY_HELD_NO_WORKTREE_VAR_0(TOOL_RESULT_SHELL_REPOSITORY_PARTIALLY_HELD_NO_WORKTREE_VAR_1)}, and this session holds only part of it. A worktree would open that repository's whole git folder to writes, so no worktree was made. Tell the user. They can start a session in the repository's top folder, or, if it is not already a working folder, add it with /add-dir.
