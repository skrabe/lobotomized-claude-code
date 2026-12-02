<!--
name: 'Tool Result: REPL block function used outside its block'
description: >-
  REPL script-check refusal when a block-declared function's name is used
  outside the block
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_REPL_BLOCK_FUNCTION_USED_OUTSIDE_BLOCK_VAR_0
-->
it declares the function ${TOOL_RESULT_REPL_BLOCK_FUNCTION_USED_OUTSIDE_BLOCK_VAR_0} in a block and uses that name outside the block, where REPL may not give it the function. Declare it outside the block, or use another name.
