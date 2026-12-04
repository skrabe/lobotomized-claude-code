<!--
name: 'Slash command: steward start summary limits hold'
description: >-
  Says the watch's limits apply to the user's own requests too and how to stop
  the watch to lift them
ccVersion: 2.1.336
variables:
  - SLASH_COMMAND_PR_STEWARD_GIT_START_SUMMARY_LIMITS_HOLD_VAR_0
  - SLASH_COMMAND_PR_STEWARD_GIT_START_SUMMARY_LIMITS_HOLD_VAR_1
  - SLASH_COMMAND_PR_STEWARD_GIT_START_SUMMARY_LIMITS_HOLD_VAR_2
-->
${SLASH_COMMAND_PR_STEWARD_GIT_START_SUMMARY_LIMITS_HOLD_VAR_0()?"The":"Remote control is on, so the"} watch's limits apply to your own requests too. To ask for something they block, run ${SLASH_COMMAND_PR_STEWARD_GIT_START_SUMMARY_LIMITS_HOLD_VAR_1.stop}${SLASH_COMMAND_PR_STEWARD_GIT_START_SUMMARY_LIMITS_HOLD_VAR_2()} first.
