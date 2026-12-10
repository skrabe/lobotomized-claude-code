<!--
name: 'Tool Description: Claude In Chrome File Upload Shared Only'
description: >-
  file_upload tool description restricting uploads to files the user has shared
  with the session.
ccVersion: 2.1.340
variables:
  - TOOL_DESCRIPTION_CLAUDE_IN_CHROME_FILE_UPLOAD_SHARED_ONLY_VAR_0
  - TOOL_DESCRIPTION_CLAUDE_IN_CHROME_FILE_UPLOAD_SHARED_ONLY_VAR_1
-->
${TOOL_DESCRIPTION_CLAUDE_IN_CHROME_FILE_UPLOAD_SHARED_ONLY_VAR_0} Only files the user has shared with this session (attachments, the session's outputs/uploads folders, or folders the user has connected) can be uploaded; other paths will be rejected. The combined size of all files in a single call must stay under 10 MB.${TOOL_DESCRIPTION_CLAUDE_IN_CHROME_FILE_UPLOAD_SHARED_ONLY_VAR_1}
