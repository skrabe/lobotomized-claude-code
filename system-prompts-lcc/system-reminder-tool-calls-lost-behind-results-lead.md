<!--
name: 'System Reminder: Tool calls without result behind results lead'
description: >-
  Lead saying the previous turn also issued calls no longer shown above that
  have no result
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_TOOL_CALLS_LOST_BEHIND_RESULTS_LEAD_VAR_0
-->
Besides the tool calls answered above, your previous turn had also issued ${SYSTEM_REMINDER_TOOL_CALLS_LOST_BEHIND_RESULTS_LEAD_VAR_0===1?"a call that is no longer shown above and that has":"calls that are no longer shown above and that have"} no result
