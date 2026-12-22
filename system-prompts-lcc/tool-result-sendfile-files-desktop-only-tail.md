<!--
name: Sent files desktop-only — tail
description: >-
  Tail of the SendUserFile tool result instructing Claude to tell the user the
  files are only visible in the desktop app, and why.
ccVersion: 2.1.288
variables:
  - TOOL_RESULT_SENDFILE_FILES_DESKTOP_ONLY_TAIL_VAR_0
  - TOOL_RESULT_SENDFILE_FILES_DESKTOP_ONLY_TAIL_VAR_1
  - TOOL_RESULT_SENDFILE_FILES_DESKTOP_ONLY_TAIL_VAR_2
-->
Tell the user the ${TOOL_RESULT_SENDFILE_FILES_DESKTOP_ONLY_TAIL_VAR_0(TOOL_RESULT_SENDFILE_FILES_DESKTOP_ONLY_TAIL_VAR_1.length,"file is","files are")} visible only on desktop. Explain why.${TOOL_RESULT_SENDFILE_FILES_DESKTOP_ONLY_TAIL_VAR_2(TOOL_RESULT_SENDFILE_FILES_DESKTOP_ONLY_TAIL_VAR_1)}
