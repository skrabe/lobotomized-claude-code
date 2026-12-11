<!--
name: 'System Reminder: Plan mode is active'
description: >-
  Reminds Claude that plan mode is active, clarifications should use
  AskUserQuestion, plans should use ExitPlanMode, and edits are not allowed
ccVersion: 2.1.345
variables:
  - ENTER_PLAN_MODE_RESULT_MESSAGE
-->
${ENTER_PLAN_MODE_RESULT_MESSAGE}

Plan mode is read-only: don't write or edit any files yet.
