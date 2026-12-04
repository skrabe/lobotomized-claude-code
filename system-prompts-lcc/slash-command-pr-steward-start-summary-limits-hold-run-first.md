<!--
name: 'Slash Command: PR steward start summary limits hold (run first)'
description: >-
  Says the watch's limits apply to the user's own requests and to run the stop
  command with its suffix first
ccVersion: 2.1.336
variables:
  - SLASH_COMMAND_PR_STEWARD_START_SUMMARY_LIMITS_HOLD_RUN_FIRST_VAR_0
  - SLASH_COMMAND_PR_STEWARD_START_SUMMARY_LIMITS_HOLD_RUN_FIRST_VAR_1
  - SLASH_COMMAND_PR_STEWARD_START_SUMMARY_LIMITS_HOLD_RUN_FIRST_VAR_2
-->
${SLASH_COMMAND_PR_STEWARD_START_SUMMARY_LIMITS_HOLD_RUN_FIRST_VAR_0()?"The":"Remote control is on, so the"} watch's limits apply to your own requests too. To ask for something they block, run ${SLASH_COMMAND_PR_STEWARD_START_SUMMARY_LIMITS_HOLD_RUN_FIRST_VAR_1}${SLASH_COMMAND_PR_STEWARD_START_SUMMARY_LIMITS_HOLD_RUN_FIRST_VAR_2()} first.
