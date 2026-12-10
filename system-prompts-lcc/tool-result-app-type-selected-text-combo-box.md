<!--
name: 'Tool result: app_type selected text in combo box'
description: >-
  Refusal for selected text in a combo box: no add path in background; how to
  REPLACE whole text, and warning if stopping.
ccVersion: 2.1.340
variables:
  - TOOL_RESULT_APP_TYPE_SELECTED_TEXT_COMBO_BOX_VAR_1
  - TOOL_RESULT_APP_TYPE_SELECTED_TEXT_COMBO_BOX_VAR_2
  - TOOL_RESULT_APP_TYPE_SELECTED_TEXT_COMBO_BOX_VAR_3
  - TOOL_RESULT_APP_TYPE_SELECTED_TEXT_COMBO_BOX_VAR_4
-->
this field holds text, and text in it is selected now, so typing would replace it; no text was written. The selection can be app_type's own doing, with nothing looking selected in the screenshot: it gives the field the keyboard focus, and a single-line field can select all its text on taking it. A repeat ends the same. Nothing is known that adds to it in the background: app_click presses a combo box and places no caret. To REPLACE the text: retry app_type with overwrite_existing: true${TOOL_RESULT_APP_TYPE_SELECTED_TEXT_COMBO_BOX_VAR_1} and the WHOLE text that should stand there; what you leave out is lost (this replaces what is selected, which is all of the text if the selection is app_type's own doing; the result names what was replaced; ${TOOL_RESULT_APP_TYPE_SELECTED_TEXT_COMBO_BOX_VAR_2}); ${TOOL_RESULT_APP_TYPE_SELECTED_TEXT_COMBO_BOX_VAR_3}. If you stop here, or that call fails, ${TOOL_RESULT_APP_TYPE_SELECTED_TEXT_COMBO_BOX_VAR_4}
