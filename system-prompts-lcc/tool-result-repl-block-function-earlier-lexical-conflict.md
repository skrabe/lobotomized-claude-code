<!--
name: 'Tool Result: REPL block function conflicts with earlier let/const/class'
description: >-
  REPL script-check refusal when a block function's name was declared with let,
  const or class by an earlier script
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_REPL_BLOCK_FUNCTION_EARLIER_LEXICAL_CONFLICT_VAR_0
-->
it declares the function ${TOOL_RESULT_REPL_BLOCK_FUNCTION_EARLIER_LEXICAL_CONFLICT_VAR_0} in a block, and an earlier script declared ${TOOL_RESULT_REPL_BLOCK_FUNCTION_EARLIER_LEXICAL_CONFLICT_VAR_0} with let, const or class. Write \`const ${TOOL_RESULT_REPL_BLOCK_FUNCTION_EARLIER_LEXICAL_CONFLICT_VAR_0} = function …\` in the block, or use another name.
