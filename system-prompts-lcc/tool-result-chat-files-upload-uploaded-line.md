<!--
name: 'Tool result: chat files uploaded line'
description: >-
  Per-file line reporting an uploaded file's name, size, version-history flag
  and ref
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_CHAT_FILES_UPLOAD_UPLOADED_LINE_VAR_0
  - TOOL_RESULT_CHAT_FILES_UPLOAD_UPLOADED_LINE_VAR_1
-->
uploaded: ${TOOL_RESULT_CHAT_FILES_UPLOAD_UPLOADED_LINE_VAR_0(TOOL_RESULT_CHAT_FILES_UPLOAD_UPLOADED_LINE_VAR_1.name)} (${TOOL_RESULT_CHAT_FILES_UPLOAD_UPLOADED_LINE_VAR_1.size} B)${TOOL_RESULT_CHAT_FILES_UPLOAD_UPLOADED_LINE_VAR_1.withHistory?", with its version history":""}, ref ${TOOL_RESULT_CHAT_FILES_UPLOAD_UPLOADED_LINE_VAR_1.ref}
