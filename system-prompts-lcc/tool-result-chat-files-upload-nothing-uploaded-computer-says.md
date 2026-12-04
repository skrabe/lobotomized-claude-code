<!--
name: 'Tool result: chat files nothing uploaded, computer says'
description: >-
  Upload result quoting why the linked computer uploaded nothing and when to
  retry or tell the person
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_CHAT_FILES_UPLOAD_NOTHING_UPLOADED_COMPUTER_SAYS_VAR_0
  - TOOL_RESULT_CHAT_FILES_UPLOAD_NOTHING_UPLOADED_COMPUTER_SAYS_VAR_1
-->
Nothing was uploaded. Claude Code on that computer says: ${TOOL_RESULT_CHAT_FILES_UPLOAD_NOTHING_UPLOADED_COMPUTER_SAYS_VAR_0(TOOL_RESULT_CHAT_FILES_UPLOAD_NOTHING_UPLOADED_COMPUTER_SAYS_VAR_1)} If that says to try again, call once more with the same refs about a minute from now; otherwise, or if that ends the same way, tell the person.
