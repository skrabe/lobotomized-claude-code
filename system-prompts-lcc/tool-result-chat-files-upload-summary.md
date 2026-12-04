<!--
name: 'Tool result: chat files upload summary'
description: >-
  Header line of the upload result counting files uploaded from the person's
  linked computer
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_CHAT_FILES_UPLOAD_SUMMARY_VAR_0
  - TOOL_RESULT_CHAT_FILES_UPLOAD_SUMMARY_VAR_1
  - TOOL_RESULT_CHAT_FILES_UPLOAD_SUMMARY_VAR_2
-->
Uploaded from the person's linked computer: ${TOOL_RESULT_CHAT_FILES_UPLOAD_SUMMARY_VAR_0} of ${TOOL_RESULT_CHAT_FILES_UPLOAD_SUMMARY_VAR_1.length}.${TOOL_RESULT_CHAT_FILES_UPLOAD_SUMMARY_VAR_0>0?` The person sees a file only once you pass its ref to ${TOOL_RESULT_CHAT_FILES_UPLOAD_SUMMARY_VAR_2}.`:""}
