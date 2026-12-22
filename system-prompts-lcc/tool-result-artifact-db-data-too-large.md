<!--
name: 'Tool Result: Artifact DB Data Too Large'
description: >-
  Artifact tool validateInput rejection returned to the model when the
  serialized `data` object exceeds the per-document UTF-8 byte cap.
ccVersion: 2.1.288
variables:
  - TOOL_RESULT_ARTIFACT_DB_DATA_TOO_LARGE_VAR_0
  - TOOL_RESULT_ARTIFACT_DB_DATA_TOO_LARGE_VAR_1
  - TOOL_RESULT_ARTIFACT_DB_DATA_TOO_LARGE_VAR_2
-->
\`data\` uses ${TOOL_RESULT_ARTIFACT_DB_DATA_TOO_LARGE_VAR_0} bytes of UTF-8 — the limit is ${TOOL_RESULT_ARTIFACT_DB_DATA_TOO_LARGE_VAR_1}.${TOOL_RESULT_ARTIFACT_DB_DATA_TOO_LARGE_VAR_2===""?" Write less per document.":TOOL_RESULT_ARTIFACT_DB_DATA_TOO_LARGE_VAR_2}
