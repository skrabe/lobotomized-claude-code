<!--
name: 'Tool result: computer use macOS TCC not granted tail'
description: >-
  Body of the TCC refusal: listed macOS permissions still not granted; don't
  retry this turn; tell the user to grant them in the desktop app.
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_COMPUTER_USE_MACOS_TCC_NOT_GRANTED_TAIL_VAR_0
-->
 macOS ${TOOL_RESULT_COMPUTER_USE_MACOS_TCC_NOT_GRANTED_TAIL_VAR_0.join(" and ")} permission(s) are still not granted. Do not retry in this turn. Let the user know these permissions need to be granted in the Claude desktop app on the computer where it's running. If the user grants them and sends a new request, you may call request_access again.
