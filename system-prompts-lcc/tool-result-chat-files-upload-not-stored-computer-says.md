<!--
name: 'Tool result: chat files not stored, computer says'
description: >-
  Per-file upload failure quoting the linked computer's reason and whether
  calling again or changing the file can help
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_CHAT_FILES_UPLOAD_NOT_STORED_COMPUTER_SAYS_VAR_0
  - TOOL_RESULT_CHAT_FILES_UPLOAD_NOT_STORED_COMPUTER_SAYS_VAR_1
  - TOOL_RESULT_CHAT_FILES_UPLOAD_NOT_STORED_COMPUTER_SAYS_VAR_2
-->
not uploaded: ${TOOL_RESULT_CHAT_FILES_UPLOAD_NOT_STORED_COMPUTER_SAYS_VAR_0.ref}. Claude Code on that computer says: ${TOOL_RESULT_CHAT_FILES_UPLOAD_NOT_STORED_COMPUTER_SAYS_VAR_1(TOOL_RESULT_CHAT_FILES_UPLOAD_NOT_STORED_COMPUTER_SAYS_VAR_0.said)} ${TOOL_RESULT_CHAT_FILES_UPLOAD_NOT_STORED_COMPUTER_SAYS_VAR_0.mayPass?TOOL_RESULT_CHAT_FILES_UPLOAD_NOT_STORED_COMPUTER_SAYS_VAR_2:"Calling again with this ref won't help unless that says so. If that names a change that you can make to the file there, make it and use the new file's ref; otherwise tell the person."}
