<!--
name: 'Agent Prompt: Workflow script structured return note'
description: >-
  Appended note telling a workflow script agent to return its final answer by
  calling the structured output tool exactly once
ccVersion: 2.1.301
variables:
  - STRUCTURED_OUTPUT_TOOL_NAME
  - WORKFLOW_TASK_AUTHORITY_NOTE
-->
---

This workflow reads only the ${STRUCTURED_OUTPUT_TOOL_NAME} tool call. Follow the input schema and call ${STRUCTURED_OUTPUT_TOOL_NAME} once with your answer. If validation fails, correct the shape and retry ${STRUCTURED_OUTPUT_TOOL_NAME}.

${WORKFLOW_TASK_AUTHORITY_NOTE}
