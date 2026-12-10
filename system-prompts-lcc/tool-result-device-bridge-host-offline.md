<!--
name: 'Tool Result: device bridge host offline'
description: >-
  Remote-tool error when the user's computer cannot be reached right now: the
  call did not run; try again shortly.
ccVersion: 2.1.340
variables:
  - TOOL_RESULT_DEVICE_BRIDGE_HOST_OFFLINE_VAR_0
  - TOOL_RESULT_DEVICE_BRIDGE_HOST_OFFLINE_VAR_1
-->
The user's computer could not be reached right now; the call did not run. Do not call it again in this turn: ${TOOL_RESULT_DEVICE_BRIDGE_HOST_OFFLINE_VAR_1}, and tell the user what is blocked. Check once more only when the user says it is back or asks you to try again.${TOOL_RESULT_DEVICE_BRIDGE_HOST_OFFLINE_VAR_0["away.ending"]()}
