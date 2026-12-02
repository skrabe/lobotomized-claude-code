<!--
name: 'Tool Result: REPL block function shadowed by enclosing declaration'
description: >-
  REPL script-check refusal when a block function's name is also declared by an
  enclosing block, loop or catch
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_REPL_BLOCK_FUNCTION_SHADOWED_BY_ENCLOSING_VAR_0
-->
it declares the function ${TOOL_RESULT_REPL_BLOCK_FUNCTION_SHADOWED_BY_ENCLOSING_VAR_0} in a block, and a block, loop or catch around it declares ${TOOL_RESULT_REPL_BLOCK_FUNCTION_SHADOWED_BY_ENCLOSING_VAR_0} too. Use another name.
