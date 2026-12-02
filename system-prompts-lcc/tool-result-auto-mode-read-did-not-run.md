<!--
name: 'Auto mode: read did not run'
description: >-
  Deny message lead for a read-only call blocked around the automatic safety
  check.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_AUTO_MODE_READ_DID_NOT_RUN_VAR_0
  - TOOL_RESULT_AUTO_MODE_READ_DID_NOT_RUN_VAR_1
-->
This read of the project did not run: ${TOOL_RESULT_AUTO_MODE_READ_DID_NOT_RUN_VAR_0}.${!TOOL_RESULT_AUTO_MODE_READ_DID_NOT_RUN_VAR_1||TOOL_RESULT_AUTO_MODE_READ_DID_NOT_RUN_VAR_1==="not_flagged"?"":" Do not repeat it in this turn: go on without it."}
