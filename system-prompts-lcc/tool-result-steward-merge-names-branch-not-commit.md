<!--
name: 'Tool Result: Steward merge names branch not commit'
description: Refuses a merge that names a branch and gives the commit-based command
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_STEWARD_MERGE_NAMES_BRANCH_NOT_COMMIT_VAR_0
  - TOOL_RESULT_STEWARD_MERGE_NAMES_BRANCH_NOT_COMMIT_VAR_1
  - TOOL_RESULT_STEWARD_MERGE_NAMES_BRANCH_NOT_COMMIT_VAR_2
-->
a merge names the commit that it brings, not a branch: a fetch can move ${TOOL_RESULT_STEWARD_MERGE_NAMES_BRANCH_NOT_COMMIT_VAR_0} while the merge waits for an answer. It holds ${TOOL_RESULT_STEWARD_MERGE_NAMES_BRANCH_NOT_COMMIT_VAR_1} now, so run \`git ${TOOL_RESULT_STEWARD_MERGE_NAMES_BRANCH_NOT_COMMIT_VAR_2} merge --no-edit ${TOOL_RESULT_STEWARD_MERGE_NAMES_BRANCH_NOT_COMMIT_VAR_1}\`
