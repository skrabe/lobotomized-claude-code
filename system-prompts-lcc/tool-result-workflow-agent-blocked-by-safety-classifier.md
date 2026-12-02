<!--
name: 'Tool Result: Workflow Agent Blocked By Safety Classifier'
description: >-
  Failure entry recorded when the safety classifier blocks a workflow agent
  spawn, naming the label and reason.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_WORKFLOW_AGENT_BLOCKED_BY_SAFETY_CLASSIFIER_VAR_0
  - TOOL_RESULT_WORKFLOW_AGENT_BLOCKED_BY_SAFETY_CLASSIFIER_VAR_1
-->
[${TOOL_RESULT_WORKFLOW_AGENT_BLOCKED_BY_SAFETY_CLASSIFIER_VAR_0}] blocked by safety classifier: ${TOOL_RESULT_WORKFLOW_AGENT_BLOCKED_BY_SAFETY_CLASSIFIER_VAR_1.reason}
