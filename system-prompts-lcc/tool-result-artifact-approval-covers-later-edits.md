<!--
name: 'Tool result: artifact approval covers later edits'
description: >-
  Ask-message clause telling that approving also covers later edits to the
  artifact in this task or conversation
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_ARTIFACT_APPROVAL_COVERS_LATER_EDITS_VAR_0
  - TOOL_RESULT_ARTIFACT_APPROVAL_COVERS_LATER_EDITS_VAR_1
  - TOOL_RESULT_ARTIFACT_APPROVAL_COVERS_LATER_EDITS_VAR_2
-->
Approving also covers later edits to ${TOOL_RESULT_ARTIFACT_APPROVAL_COVERS_LATER_EDITS_VAR_0(TOOL_RESULT_ARTIFACT_APPROVAL_COVERS_LATER_EDITS_VAR_1)} in this ${TOOL_RESULT_ARTIFACT_APPROVAL_COVERS_LATER_EDITS_VAR_2()?"task":"conversation"}.
