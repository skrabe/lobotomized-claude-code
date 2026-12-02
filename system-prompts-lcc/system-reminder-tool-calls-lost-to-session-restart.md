<!--
name: 'System Reminder: Tool calls lost to session restart'
description: >-
  Lists earlier tool calls that have no result (after a restart or no longer
  shown) and tells Claude to check whether they ran before issuing them again
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_TOOL_CALLS_LOST_TO_SESSION_RESTART_VAR_0
  - SYSTEM_REMINDER_TOOL_CALLS_LOST_TO_SESSION_RESTART_VAR_1
  - SYSTEM_REMINDER_TOOL_CALLS_LOST_TO_SESSION_RESTART_VAR_2
  - SYSTEM_REMINDER_TOOL_CALLS_LOST_TO_SESSION_RESTART_VAR_3
-->
${SYSTEM_REMINDER_TOOL_CALLS_LOST_TO_SESSION_RESTART_VAR_0}: ${SYSTEM_REMINDER_TOOL_CALLS_LOST_TO_SESSION_RESTART_VAR_1.join(", ")} — ${SYSTEM_REMINDER_TOOL_CALLS_LOST_TO_SESSION_RESTART_VAR_2===1?"it":"they"} may not have run, or not completely.${SYSTEM_REMINDER_TOOL_CALLS_LOST_TO_SESSION_RESTART_VAR_3} Check before issuing ${SYSTEM_REMINDER_TOOL_CALLS_LOST_TO_SESSION_RESTART_VAR_2===1?"it":"them"} again, and decide whether ${SYSTEM_REMINDER_TOOL_CALLS_LOST_TO_SESSION_RESTART_VAR_2===1?"it is":"they are"} still needed.
