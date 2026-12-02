<!--
name: 'Tool result: workflow agent schema unreviewed auto-mode deny'
description: >-
  Deny message telling a workflow agent whose output schema wasn't reviewed not
  to retry and to call the structured-output tool now.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_WORKFLOW_AGENT_SCHEMA_UNREVIEWED_AUTO_MODE_DENY_VAR_0
  - TOOL_RESULT_WORKFLOW_AGENT_SCHEMA_UNREVIEWED_AUTO_MODE_DENY_VAR_1
-->
${TOOL_RESULT_WORKFLOW_AGENT_SCHEMA_UNREVIEWED_AUTO_MODE_DENY_VAR_0} was not run. This agent's output schema wasn't reviewed before the agent started, so its tool calls can't run in auto mode. Do not retry or try another tool. Call ${TOOL_RESULT_WORKFLOW_AGENT_SCHEMA_UNREVIEWED_AUTO_MODE_DENY_VAR_1.structuredOutputToolName} now with what you have, and say what you could not finish.
