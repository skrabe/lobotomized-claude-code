<!--
name: 'Tool result: app_type content not read'
description: >-
  Field content could not be read so it may not be empty; screenshot, retry
  once, or proceed regardless with overwrite.
ccVersion: 2.1.340
variables:
  - TOOL_RESULT_APP_TYPE_CONTENT_NOT_READ_VAR_1
-->
positional insert (set AXSelectedText) didn't take here, and the only fallback is replacing the WHOLE field's content (set AXValue), but what the field holds could not be read, so it may not be empty. Take an app_screenshot first: it shows what the field holds and whether this text landed after all. If the text is not there, retry the same call once; if this same refusal comes back, do not repeat it. To proceed regardless, retry app_type with overwrite_existing: true${TOOL_RESULT_APP_TYPE_CONTENT_NOT_READ_VAR_1} (this can replace ALL of the field's content, which may not come back in the result)
