<!--
name: 'Tool Result: REPL block function with eval call'
description: REPL script-check refusal for a function declared in a block that calls eval
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_REPL_BLOCK_FUNCTION_WITH_EVAL_VAR_0
-->
it declares the function ${TOOL_RESULT_REPL_BLOCK_FUNCTION_WITH_EVAL_VAR_0.id.name} in a block that contains a call of eval. REPL can't run eval. Remove the call, or declare the function outside the block.
