<!--
name: 'Slash Command: Steward ask rules wait at prompt'
description: >-
  Says the session's ask rules make the watch wait at each matching git command
  until the user answers
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_STEWARD_ASK_RULES_WAIT_AT_PROMPT_VAR_0
-->
This session's rules ask before some git commands (see /permissions). ${SLASH_COMMAND_STEWARD_ASK_RULES_WAIT_AT_PROMPT_VAR_0==="Claude"?"While I watch, I wait":"While it watches, Claude waits"} at each of those until you answer, whatever the other lines say.
