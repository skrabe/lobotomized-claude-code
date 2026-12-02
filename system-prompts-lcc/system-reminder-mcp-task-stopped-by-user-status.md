<!--
name: 'System Reminder: MCP task stopped by user status'
description: >-
  Status message recorded for an MCP task stopped by the user or the connected
  app
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_MCP_TASK_STOPPED_BY_USER_STATUS_VAR_0
  - SYSTEM_REMINDER_MCP_TASK_STOPPED_BY_USER_STATUS_VAR_1
  - SYSTEM_REMINDER_MCP_TASK_STOPPED_BY_USER_STATUS_VAR_2
-->
stopped by the user${SYSTEM_REMINDER_MCP_TASK_STOPPED_BY_USER_STATUS_VAR_0==="user"?"":" or by the app connected to this session"}. ${SYSTEM_REMINDER_MCP_TASK_STOPPED_BY_USER_STATUS_VAR_1(SYSTEM_REMINDER_MCP_TASK_STOPPED_BY_USER_STATUS_VAR_2)}
