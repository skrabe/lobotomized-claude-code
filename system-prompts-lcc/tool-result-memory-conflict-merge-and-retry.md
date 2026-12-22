<!--
name: 'Tool Result: Memory conflict merge and retry'
description: >-
  Clause appended to a memory_write conflict tool_result when the current
  content is returned, telling the model to merge and retry with the given
  if_version.
ccVersion: 2.1.224
variables:
  - TOOL_RESULT_MEMORY_CONFLICT_MERGE_AND_RETRY_VAR_0
  - TOOL_RESULT_MEMORY_CONFLICT_MERGE_AND_RETRY_VAR_1
-->
Merge your change into the content below and call ${TOOL_RESULT_MEMORY_CONFLICT_MERGE_AND_RETRY_VAR_0} again with if_version=${TOOL_RESULT_MEMORY_CONFLICT_MERGE_AND_RETRY_VAR_1}.
