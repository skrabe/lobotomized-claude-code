<!--
name: 'Tool result: computer-use pointer moved refusal'
description: >-
  Computer-use refusal when the pointer is not where Claude moved it before a
  press.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_COMPUTER_USE_POINTER_MOVED_REFUSAL_VAR_0
-->
The pointer is not where Claude moved it, so ${TOOL_RESULT_COMPUTER_USE_POINTER_MOVED_REFUSAL_VAR_0?"only part of the double or triple click was sent. Take a screenshot to see what it did":"no mouse button was pressed"}. If the user moved the mouse, try again. If this keeps happening, an app may be holding the pointer, or the display settings changed since Claude Code started: ask the user to do this step or to restart Claude Code.
