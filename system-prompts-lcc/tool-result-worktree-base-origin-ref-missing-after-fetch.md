<!--
name: 'Tool Result: Worktree base origin ref missing after fetch'
description: >-
  Explains that the origin fetch succeeded but the repository may have no such
  ref afterwards
ccVersion: 2.1.340
variables:
  - TOOL_RESULT_WORKTREE_BASE_ORIGIN_REF_MISSING_AFTER_FETCH_VAR_1
  - TOOL_RESULT_WORKTREE_BASE_ORIGIN_REF_MISSING_AFTER_FETCH_VAR_2
-->
 failed, and its output is not shown. The fetch from origin succeeded, so it may be that this repository has no such ref afterwards (for example a single-branch clone of another branch, or a bare clone without a fetch refspec), or that the git that Claude Code runs (which may not be the one in your shell) is not working. Running git status in this repository may show which. To start worktrees from your current HEAD instead, set worktree.baseRef to "head" in Claude Code settings.${TOOL_RESULT_WORKTREE_BASE_ORIGIN_REF_MISSING_AFTER_FETCH_VAR_1} ${TOOL_RESULT_WORKTREE_BASE_ORIGIN_REF_MISSING_AFTER_FETCH_VAR_2}
