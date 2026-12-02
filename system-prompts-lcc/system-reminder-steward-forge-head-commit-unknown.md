<!--
name: 'System Reminder: Steward forge head commit unknown'
description: >-
  Tells Claude the forge didn't report the branch's head commit, so retry, then
  leave the merge to the user after three failures
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_STEWARD_FORGE_HEAD_COMMIT_UNKNOWN_VAR_0
  - SYSTEM_REMINDER_STEWARD_FORGE_HEAD_COMMIT_UNKNOWN_VAR_1
  - SYSTEM_REMINDER_STEWARD_FORGE_HEAD_COMMIT_UNKNOWN_VAR_2
-->
${SYSTEM_REMINDER_STEWARD_FORGE_HEAD_COMMIT_UNKNOWN_VAR_0} didn't say which commit ${SYSTEM_REMINDER_STEWARD_FORGE_HEAD_COMMIT_UNKNOWN_VAR_1} stands at, so whether ${SYSTEM_REMINDER_STEWARD_FORGE_HEAD_COMMIT_UNKNOWN_VAR_2} names that commit can't be told. Try again in a moment. If that fails three times, leave this merge to the user for this pass
