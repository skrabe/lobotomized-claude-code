<!--
name: 'Tool Result: Artifact DB Invalid Argument'
description: >-
  Artifact read_db/write_db error message for a 400/413/422 from the artifact
  database backend.
ccVersion: 2.1.340
variables:
  - TOOL_RESULT_ARTIFACT_DB_INVALID_ARGUMENT_VAR_0
  - TOOL_RESULT_ARTIFACT_DB_INVALID_ARGUMENT_VAR_1
-->
${TOOL_RESULT_ARTIFACT_DB_INVALID_ARGUMENT_VAR_0}): invalid request${TOOL_RESULT_ARTIFACT_DB_INVALID_ARGUMENT_VAR_1!==void 0?` (reason: ${TOOL_RESULT_ARTIFACT_DB_INVALID_ARGUMENT_VAR_1})`:""}, and the same call gets the same answer
