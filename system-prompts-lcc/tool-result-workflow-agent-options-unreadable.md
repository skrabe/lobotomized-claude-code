<!--
name: 'Tool result: workflow agent() options unreadable'
description: >-
  Workflow agent() error when its options can't be read as plain data, with how
  to write them.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_WORKFLOW_AGENT_OPTIONS_UNREADABLE_VAR_0
-->
agent() could not read ${TOOL_RESULT_WORKFLOW_AGENT_OPTIONS_UNREADABLE_VAR_0} as plain data, so the agent was not started. Write the options as an object literal: agentType and isolation as strings, disallowedTools and bashCommandClamp as arrays of strings, and no Proxy, getter, or inherited or non-enumerable property.
