<!--
name: 'Tool Result: REPL hook result shape mismatch'
description: >-
  REPL refusal when a tool call's result (rewritten by a managed PostToolUse
  hook or tool.call step) does not match its output shape.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_REPL_HOOK_RESULT_SHAPE_MISMATCH_VAR_0
  - TOOL_RESULT_REPL_HOOK_RESULT_SHAPE_MISMATCH_VAR_1
  - TOOL_RESULT_REPL_HOOK_RESULT_SHAPE_MISMATCH_VAR_2
  - TOOL_RESULT_REPL_HOOK_RESULT_SHAPE_MISMATCH_VAR_3
-->
${TOOL_RESULT_REPL_HOOK_RESULT_SHAPE_MISMATCH_VAR_0?`${TOOL_RESULT_REPL_HOOK_RESULT_SHAPE_MISMATCH_VAR_1.name} ran, and then `:""}${TOOL_RESULT_REPL_HOOK_RESULT_SHAPE_MISMATCH_VAR_2.rewritten?"a managed PostToolUse hook rewrote":`${TOOL_RESULT_REPL_HOOK_RESULT_SHAPE_MISMATCH_VAR_0?"the ":""}tool.call step resolved`} ${TOOL_RESULT_REPL_HOOK_RESULT_SHAPE_MISMATCH_VAR_1.name} with a result that does not match its output shape: ${TOOL_RESULT_REPL_HOOK_RESULT_SHAPE_MISMATCH_VAR_3.error.message}
