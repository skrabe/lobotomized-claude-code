<!--
name: 'Tool Result: Computer Use Would Replace Content'
description: >-
  Tells the model the previous field content is returned so a mistaken overwrite
  can be restored, or to type with display-scope tools at the cursor.
ccVersion: 2.1.340
variables:
  - TOOL_RESULT_COMPUTER_USE_WOULD_REPLACE_CONTENT_VAR_1
  - TOOL_RESULT_COMPUTER_USE_WOULD_REPLACE_CONTENT_VAR_2
-->
positional insert (set AXSelectedText) didn't take here, and the only fallback is replacing the WHOLE field's content (set AXValue), but the field is not empty. To proceed, retry app_type with overwrite_existing: true${TOOL_RESULT_COMPUTER_USE_WOULD_REPLACE_CONTENT_VAR_1} (this replaces ALL of the field's content; ${TOOL_RESULT_COMPUTER_USE_WOULD_REPLACE_CONTENT_VAR_2}). Or use the display-scope tools, which type at the actual cursor position
