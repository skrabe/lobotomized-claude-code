<!--
name: 'Data: Artifacts unavailable under deny rule event'
description: >-
  Task-notification event telling Claude a deny rule keeps the Artifact tool off
  and what to tell the user
ccVersion: 2.1.334
variables:
  - DATA_TASK_NOTIFICATION_ARTIFACTS_UNAVAILABLE_DENY_RULE_EVENT_VAR_0
-->
The MCP server ${DATA_TASK_NOTIFICATION_ARTIFACTS_UNAVAILABLE_DENY_RULE_EVENT_VAR_0} is not connected, and a deny rule on its tools keeps the built-in Artifact tool off. This session has no Artifact tools until the server connects again, the rule is removed or Claude Code restarts. If the user asks for an artifact, tell them so. In a terminal, they can check /mcp, /login, and /permissions.
