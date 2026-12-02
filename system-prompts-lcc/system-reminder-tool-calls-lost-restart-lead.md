<!--
name: 'System Reminder: Tool calls lost to restart lead'
description: >-
  Lead saying the session restarted during the previous turn and some issued
  calls lost their results
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_TOOL_CALLS_LOST_RESTART_LEAD_VAR_0
-->
This session restarted during your previous turn. Besides the tool calls answered above, that turn had also issued ${SYSTEM_REMINDER_TOOL_CALLS_LOST_RESTART_LEAD_VAR_0===1?"a call whose result was":"calls whose results were"} lost to the restart
