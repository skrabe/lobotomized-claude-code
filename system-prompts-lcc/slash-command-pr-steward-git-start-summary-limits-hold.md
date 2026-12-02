<!--
name: 'PR steward git start summary: limits hold for user'
description: >-
  Start-summary line saying the watch's limits also apply to the user's own
  requests, and how to stop the watch to lift them.
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_PR_STEWARD_GIT_START_SUMMARY_LIMITS_HOLD_VAR_0
  - SLASH_COMMAND_PR_STEWARD_GIT_START_SUMMARY_LIMITS_HOLD_VAR_1
-->
${SLASH_COMMAND_PR_STEWARD_GIT_START_SUMMARY_LIMITS_HOLD_VAR_0()?"The":"Remote control is on, so the"} watch's limits apply to your own requests too. To ask for something they block, run ${SLASH_COMMAND_PR_STEWARD_GIT_START_SUMMARY_LIMITS_HOLD_VAR_1.stop} first.
