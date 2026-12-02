<!--
name: 'Data: Artifacts unavailable after login change event'
description: >-
  Task-notification event telling Claude the login change left no working
  Artifact tools
ccVersion: 2.1.334
variables:
  - DATA_TASK_NOTIFICATION_ARTIFACTS_UNAVAILABLE_LOGIN_EVENT_VAR_0
-->
The login changed earlier in this session, which has no working Artifact tools now. They may come back once the MCP server ${DATA_TASK_NOTIFICATION_ARTIFACTS_UNAVAILABLE_LOGIN_EVENT_VAR_0} connects for this login, or after a restart of Claude Code. If the user asks for an artifact, tell them so.
