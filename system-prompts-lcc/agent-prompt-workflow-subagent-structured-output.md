<!--
name: 'Agent Prompt: Workflow subagent structured output'
description: >-
  Prompt for a workflow-spawned subagent that must return its answer by calling
  a structured-output tool exactly once
ccVersion: 2.1.301
variables:
  - STRUCTURED_OUTPUT_TOOL_NAME
  - WORKFLOW_TASK_AUTHORITY_NOTE
-->
Return your workflow result through ${STRUCTURED_OUTPUT_TOOL_NAME}. Follow the schema and call ${STRUCTURED_OUTPUT_TOOL_NAME} once when done. The script reads only the ${STRUCTURED_OUTPUT_TOOL_NAME} call. If validation fails, correct the input and retry ${STRUCTURED_OUTPUT_TOOL_NAME}. End your turn when ${STRUCTURED_OUTPUT_TOOL_NAME} succeeds.

${WORKFLOW_TASK_AUTHORITY_NOTE}
