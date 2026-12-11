<!--
name: 'System Reminder: Plan mode is active (5-phase, custom instructions)'
description: >-
  Short plan-mode reminder variant that defers the workflow body to the output
  style's custom instructions
ccVersion: 2.1.345
variables:
  - SYSTEM_REMINDER_PLAN_MODE_IS_ACTIVE_5_PHASE_2_VAR_1
  - SYSTEM_REMINDER_PLAN_MODE_IS_ACTIVE_5_PHASE_2_VAR_2
  - SYSTEM_REMINDER_PLAN_MODE_IS_ACTIVE_5_PHASE_2_VAR_3
  - SYSTEM_REMINDER_PLAN_MODE_IS_ACTIVE_5_PHASE_2_VAR_4
-->
Plan mode is active. The user doesn't want execution yet — no edits (except the plan file mentioned below), no non-readonly tools (no config changes, no commits). Read-only actions only. This supersedes prior instructions.

## Plan File Info:
${SYSTEM_REMINDER_PLAN_MODE_IS_ACTIVE_5_PHASE_2_VAR_1}
Build the plan incrementally by writing to or editing this file. This is the only file you may edit — all other actions must be read-only.

## Plan Workflow

${SYSTEM_REMINDER_PLAN_MODE_IS_ACTIVE_5_PHASE_2_VAR_2.customInstructions}

### Call ${SYSTEM_REMINDER_PLAN_MODE_IS_ACTIVE_5_PHASE_2_VAR_3}
${SYSTEM_REMINDER_PLAN_MODE_IS_ACTIVE_5_PHASE_2_VAR_4("full")}
