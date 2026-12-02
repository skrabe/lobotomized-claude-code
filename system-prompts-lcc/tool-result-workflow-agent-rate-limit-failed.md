<!--
name: 'Tool Result: Workflow Agent Rate Limit Failed'
description: >-
  Failure entry recorded when a workflow agent hits a rate limit, naming the
  agent's label, the limit detail and the error text.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_WORKFLOW_AGENT_RATE_LIMIT_FAILED_VAR_0
  - TOOL_RESULT_WORKFLOW_AGENT_RATE_LIMIT_FAILED_VAR_1
  - TOOL_RESULT_WORKFLOW_AGENT_RATE_LIMIT_FAILED_VAR_2
-->
[${TOOL_RESULT_WORKFLOW_AGENT_RATE_LIMIT_FAILED_VAR_0}] failed: ${TOOL_RESULT_WORKFLOW_AGENT_RATE_LIMIT_FAILED_VAR_1}: ${TOOL_RESULT_WORKFLOW_AGENT_RATE_LIMIT_FAILED_VAR_2.apiError.text}
