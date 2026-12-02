<!--
name: 'Tool result: edit refused, UTF-16LE file has odd length'
description: >-
  Edit/notebook validateInput error when a UTF-16LE file has an odd byte count,
  so nothing was written.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_EDIT_FILE_UTF16LE_ODD_LENGTH_VAR_0
  - TOOL_RESULT_EDIT_FILE_UTF16LE_ODD_LENGTH_VAR_2
  - TOOL_RESULT_EDIT_FILE_UTF16LE_ODD_LENGTH_VAR_1
-->
File ${TOOL_RESULT_EDIT_FILE_UTF16LE_ODD_LENGTH_VAR_0[TOOL_RESULT_EDIT_FILE_UTF16LE_ODD_LENGTH_VAR_2]}. Saving it would drop its last byte, so nothing was written. Fix its length with a shell command, or ask the user, then ${TOOL_RESULT_EDIT_FILE_UTF16LE_ODD_LENGTH_VAR_1} it again.
