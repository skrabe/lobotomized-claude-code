<!--
name: 'Tool Description: Claude In Chrome File Upload Session Readable'
description: >-
  file_upload tool description for the client-populated files schema, allowing
  any path this session can read.
ccVersion: 2.1.340
variables:
  - TOOL_DESCRIPTION_CLAUDE_IN_CHROME_FILE_UPLOAD_SESSION_READABLE_VAR_0
  - TOOL_DESCRIPTION_CLAUDE_IN_CHROME_FILE_UPLOAD_SESSION_READABLE_VAR_1
-->
${TOOL_DESCRIPTION_CLAUDE_IN_CHROME_FILE_UPLOAD_SESSION_READABLE_VAR_0} Pass `paths` of files this session can read (attachments, the session's working, outputs, or uploads folders, or folders the user has connected); a path the client's file-read permissions or the host does not allow is rejected. The combined size of all files in a single call must stay under 10 MB.${TOOL_DESCRIPTION_CLAUDE_IN_CHROME_FILE_UPLOAD_SESSION_READABLE_VAR_1}
