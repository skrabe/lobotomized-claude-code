<!--
name: 'Tool Result: Workflow Agent API Error Failed'
description: >-
  Failure entry recorded when a workflow agent ends on an API error, naming the
  agent's label and the error text.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_WORKFLOW_AGENT_API_ERROR_FAILED_VAR_0
  - TOOL_RESULT_WORKFLOW_AGENT_API_ERROR_FAILED_VAR_1
-->
[${TOOL_RESULT_WORKFLOW_AGENT_API_ERROR_FAILED_VAR_0}] failed: ${TOOL_RESULT_WORKFLOW_AGENT_API_ERROR_FAILED_VAR_1.apiError.text}
