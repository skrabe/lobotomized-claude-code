<!--
name: 'Tool Result: Workflow script invisible character escape'
description: >-
  Rejects a workflow script holding a character a permission check may not see
  and says to escape or remove it
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_WORKFLOW_SCRIPT_INVISIBLE_CHARACTER_ESCAPE_VAR_0
  - TOOL_RESULT_WORKFLOW_SCRIPT_INVISIBLE_CHARACTER_ESCAPE_VAR_1
-->
The script holds a character (U+${TOOL_RESULT_WORKFLOW_SCRIPT_INVISIBLE_CHARACTER_ESCAPE_VAR_0}) that a permission check may not see. Inside a string, write each one as a \\u escape, like ${TOOL_RESULT_WORKFLOW_SCRIPT_INVISIBLE_CHARACTER_ESCAPE_VAR_1}. Elsewhere, remove it.
