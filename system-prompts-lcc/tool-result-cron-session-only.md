<!--
name: 'Tool Result: Cron session-only'
description: Says a scheduled job is session-only and not written to disk
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_CRON_SESSION_ONLY_VAR_0
  - TOOL_RESULT_CRON_SESSION_ONLY_VAR_1
-->
Session-only (not written to disk, dies when Claude exits)${TOOL_RESULT_CRON_SESSION_ONLY_VAR_0()?`. This session can't save jobs to disk, because it ${TOOL_RESULT_CRON_SESSION_ONLY_VAR_1()}`:""}
