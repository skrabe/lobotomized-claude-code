<!--
name: 'Tool result: chat files upload too large'
description: >-
  Upload failure reason giving the file store's per-file size cap and telling
  Claude to shrink or split the file or tell the person
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_CHAT_FILES_UPLOAD_TOO_LARGE_VAR_0
-->
It is too large: Claude's file store takes at most ${TOOL_RESULT_CHAT_FILES_UPLOAD_TOO_LARGE_VAR_0/1048576} MiB a file from a person's computer. Make it smaller or split it there and use the new file's ref; if that can't be done, tell the person that it stays on that computer.
