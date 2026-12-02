<!--
name: 'Tool Result: Workflow Agent Blocked Unreviewed'
description: >-
  Failure entry recorded when a workflow agent spawn is blocked without
  classifier review, naming the label and reason.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_WORKFLOW_AGENT_BLOCKED_UNREVIEWED_VAR_0
  - TOOL_RESULT_WORKFLOW_AGENT_BLOCKED_UNREVIEWED_VAR_1
-->
[${TOOL_RESULT_WORKFLOW_AGENT_BLOCKED_UNREVIEWED_VAR_0}] blocked: ${TOOL_RESULT_WORKFLOW_AGENT_BLOCKED_UNREVIEWED_VAR_1.reason}
