<!--
name: 'Tool Result: Steward merge commit not current'
description: Refuses a merge whose commit is not what the head or base ref holds now
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_STEWARD_MERGE_COMMIT_NOT_CURRENT_VAR_0
  - TOOL_RESULT_STEWARD_MERGE_COMMIT_NOT_CURRENT_VAR_1
  - TOOL_RESULT_STEWARD_MERGE_COMMIT_NOT_CURRENT_VAR_2
-->
${TOOL_RESULT_STEWARD_MERGE_COMMIT_NOT_CURRENT_VAR_0} isn't the commit that ${TOOL_RESULT_STEWARD_MERGE_COMMIT_NOT_CURRENT_VAR_1} or ${TOOL_RESULT_STEWARD_MERGE_COMMIT_NOT_CURRENT_VAR_2} holds in this checkout now. It may have moved since you read it: run the lines written out ahead of this merge again, then put the id that they print in the merge. If that fails three times, leave this merge to the user
