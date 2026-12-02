<!--
name: 'Tool Result: REPL use before declaration finished'
description: >-
  REPL script-check refusal when a name may be used before its declaring line
  finished (TDZ)
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_REPL_USE_BEFORE_DECLARATION_FINISHED_VAR_0
  - TOOL_RESULT_REPL_USE_BEFORE_DECLARATION_FINISHED_VAR_1
-->
it may use ${TOOL_RESULT_REPL_USE_BEFORE_DECLARATION_FINISHED_VAR_0} before the line that declares it has finished${TOOL_RESULT_REPL_USE_BEFORE_DECLARATION_FINISHED_VAR_1===void 0?"":`, through ${TOOL_RESULT_REPL_USE_BEFORE_DECLARATION_FINISHED_VAR_1}`}. JavaScript throws if it does, and REPL would not. Move the declaration up. If its value uses ${TOOL_RESULT_REPL_USE_BEFORE_DECLARATION_FINISHED_VAR_0} itself, write \`let ${TOOL_RESULT_REPL_USE_BEFORE_DECLARATION_FINISHED_VAR_0};\` first and then assign. To keep an earlier script's ${TOOL_RESULT_REPL_USE_BEFORE_DECLARATION_FINISHED_VAR_0}, assign with no const or let.
