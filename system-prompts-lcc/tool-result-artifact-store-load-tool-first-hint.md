<!--
name: 'Tool Result: Artifact store load tool first hint'
description: Hint to load the store tool via ToolSearch select before writing
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_ARTIFACT_STORE_LOAD_TOOL_FIRST_HINT_VAR_0
  - TOOL_RESULT_ARTIFACT_STORE_LOAD_TOOL_FIRST_HINT_VAR_1
-->
If ${TOOL_RESULT_ARTIFACT_STORE_LOAD_TOOL_FIRST_HINT_VAR_0} is not loaded, load it first: call ${TOOL_RESULT_ARTIFACT_STORE_LOAD_TOOL_FIRST_HINT_VAR_1} with query "select:${TOOL_RESULT_ARTIFACT_STORE_LOAD_TOOL_FIRST_HINT_VAR_0}".
