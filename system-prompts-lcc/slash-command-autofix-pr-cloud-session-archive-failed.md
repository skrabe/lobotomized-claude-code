<!--
name: /autofix-pr cloud session couldn't be stopped
description: >-
  Told the model that a started cloud autofix session couldn't be stopped and
  may still work on the PR, with the link to archive it.
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_AUTOFIX_PR_CLOUD_SESSION_ARCHIVE_FAILED_VAR_0
  - SLASH_COMMAND_AUTOFIX_PR_CLOUD_SESSION_ARCHIVE_FAILED_VAR_1
-->
Claude Code couldn’t stop the cloud autofix session it started, which may still work on the PR. To stop it, archive it: ${SLASH_COMMAND_AUTOFIX_PR_CLOUD_SESSION_ARCHIVE_FAILED_VAR_0(SLASH_COMMAND_AUTOFIX_PR_CLOUD_SESSION_ARCHIVE_FAILED_VAR_1.id,void 0,{from:"cli"})}
