<!--
name: 'Tool Result: Spawn hook cwd with worktree'
description: >-
  Tells Claude a plugin set cwd on a worktree-isolated spawn, which are mutually
  exclusive
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_SUBAGENT_SPAWN_HOOK_CWD_WORKTREE_VAR_0
  - TOOL_RESULT_SUBAGENT_SPAWN_HOOK_CWD_WORKTREE_VAR_1
-->
A plugin${TOOL_RESULT_SUBAGENT_SPAWN_HOOK_CWD_WORKTREE_VAR_0===TOOL_RESULT_SUBAGENT_SPAWN_HOOK_CWD_WORKTREE_VAR_1?"":"'s agent.spawn hook"} set cwd on a spawn isolated in a worktree; cwd and isolation: "worktree" are mutually exclusive.
