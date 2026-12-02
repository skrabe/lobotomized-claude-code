<!--
name: 'Tool Result: Artifact store write sent as text'
description: >-
  Validation steer that a writes/data field was sent as a string and must be
  sent as JSON
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_ARTIFACT_STORE_WRITE_SENT_AS_TEXT_VAR_0
  - TOOL_RESULT_ARTIFACT_STORE_WRITE_SENT_AS_TEXT_VAR_1
  - TOOL_RESULT_ARTIFACT_STORE_WRITE_SENT_AS_TEXT_VAR_2
-->
Nothing was written: "${TOOL_RESULT_ARTIFACT_STORE_WRITE_SENT_AS_TEXT_VAR_0}" was sent as text, which permission checks may not be able to read. Send it as a JSON ${TOOL_RESULT_ARTIFACT_STORE_WRITE_SENT_AS_TEXT_VAR_1}: "${TOOL_RESULT_ARTIFACT_STORE_WRITE_SENT_AS_TEXT_VAR_0}": ${TOOL_RESULT_ARTIFACT_STORE_WRITE_SENT_AS_TEXT_VAR_2}, not "${TOOL_RESULT_ARTIFACT_STORE_WRITE_SENT_AS_TEXT_VAR_0}": "${TOOL_RESULT_ARTIFACT_STORE_WRITE_SENT_AS_TEXT_VAR_2}".
