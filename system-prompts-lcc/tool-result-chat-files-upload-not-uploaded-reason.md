<!--
name: 'Tool result: chat files not uploaded with reason'
description: >-
  Per-file line naming the ref that was not uploaded followed by the reason text
  for its failure kind
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_CHAT_FILES_UPLOAD_NOT_UPLOADED_REASON_VAR_0
  - TOOL_RESULT_CHAT_FILES_UPLOAD_NOT_UPLOADED_REASON_VAR_1
-->
not uploaded: ${TOOL_RESULT_CHAT_FILES_UPLOAD_NOT_UPLOADED_REASON_VAR_0.ref}. ${TOOL_RESULT_CHAT_FILES_UPLOAD_NOT_UPLOADED_REASON_VAR_1[TOOL_RESULT_CHAT_FILES_UPLOAD_NOT_UPLOADED_REASON_VAR_0.why]}
