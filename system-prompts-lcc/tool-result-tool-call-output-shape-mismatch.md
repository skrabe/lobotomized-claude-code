<!--
name: 'Tool result: tool.call output shape mismatch'
description: >-
  Tool result when a hook-resolved or rewritten result does not match the tool's
  output shape.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_TOOL_CALL_OUTPUT_SHAPE_MISMATCH_VAR_0
  - TOOL_RESULT_TOOL_CALL_OUTPUT_SHAPE_MISMATCH_VAR_1
  - TOOL_RESULT_TOOL_CALL_OUTPUT_SHAPE_MISMATCH_VAR_2
-->
${TOOL_RESULT_TOOL_CALL_OUTPUT_SHAPE_MISMATCH_VAR_0?`${TOOL_RESULT_TOOL_CALL_OUTPUT_SHAPE_MISMATCH_VAR_1.name} ran, and then `:""}${TOOL_RESULT_TOOL_CALL_OUTPUT_SHAPE_MISMATCH_VAR_2.rewritten?"a managed PostToolUse hook rewrote":`${TOOL_RESULT_TOOL_CALL_OUTPUT_SHAPE_MISMATCH_VAR_0?"the ":""}tool.call step resolved`} ${TOOL_RESULT_TOOL_CALL_OUTPUT_SHAPE_MISMATCH_VAR_1.name} with a result that does not match its output shape: 
