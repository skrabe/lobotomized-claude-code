<!--
name: Message attachments desktop-only — tail
description: >-
  Tail of the message tool result instructing Claude to tell the user that
  attachments not relayed to Remote Control are only visible in the desktop app.
ccVersion: 2.1.288
variables:
  - TOOL_RESULT_SENDMESSAGE_ATTACHMENTS_DESKTOP_ONLY_TAIL_VAR_0
  - TOOL_RESULT_SENDMESSAGE_ATTACHMENTS_DESKTOP_ONLY_TAIL_VAR_1
  - TOOL_RESULT_SENDMESSAGE_ATTACHMENTS_DESKTOP_ONLY_TAIL_VAR_2
-->
Tell the user the ${TOOL_RESULT_SENDMESSAGE_ATTACHMENTS_DESKTOP_ONLY_TAIL_VAR_0(TOOL_RESULT_SENDMESSAGE_ATTACHMENTS_DESKTOP_ONLY_TAIL_VAR_1.length,"attachment is","attachments are")} visible only on desktop. Explain why.${TOOL_RESULT_SENDMESSAGE_ATTACHMENTS_DESKTOP_ONLY_TAIL_VAR_2(TOOL_RESULT_SENDMESSAGE_ATTACHMENTS_DESKTOP_ONLY_TAIL_VAR_1)}
