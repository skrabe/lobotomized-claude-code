<!--
name: 'Slash command: /autofix-pr cancelled session may have started'
description: >-
  Warns the cloud session may have started despite cancellation and to archive
  it
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_AUTOFIX_PR_CANCELLED_SESSION_MAY_HAVE_STARTED_VAR_0
  - SLASH_COMMAND_AUTOFIX_PR_CANCELLED_SESSION_MAY_HAVE_STARTED_VAR_1
-->
The cloud session may have started even though /autofix-pr was cancelled, and it may work on ${SLASH_COMMAND_AUTOFIX_PR_CANCELLED_SESSION_MAY_HAVE_STARTED_VAR_0}. Check ${SLASH_COMMAND_AUTOFIX_PR_CANCELLED_SESSION_MAY_HAVE_STARTED_VAR_1()}/code. If it’s there, archive it.
