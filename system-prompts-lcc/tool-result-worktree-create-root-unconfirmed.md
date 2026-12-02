<!--
name: 'Tool result: worktree root unconfirmed'
description: >-
  Worktree creation refused because the repository root found could not be
  confirmed as a checkout or bare repository.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_WORKTREE_CREATE_ROOT_UNCONFIRMED_VAR_0
  - TOOL_RESULT_WORKTREE_CREATE_ROOT_UNCONFIRMED_VAR_1
-->
No worktree was made: ${TOOL_RESULT_WORKTREE_CREATE_ROOT_UNCONFIRMED_VAR_0(TOOL_RESULT_WORKTREE_CREATE_ROOT_UNCONFIRMED_VAR_1)}, the root found for this repository, could not be confirmed as a checkout or a bare repository. Try again from the repository's own checkout, not a worktree of it (for a submodule, its folder in the outer repository). If its git folder is kept apart (--separate-git-dir), use a plain clone. If you don't recognise that folder, a .git file planted in or above the current folder may point to it: read that file before running git.
