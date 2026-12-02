<!--
name: 'System Reminder: Steward unavailable and stopped'
description: >-
  Says /steward is no longer available so it stopped and no tool runs until the
  user types again
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_STEWARD_UNAVAILABLE_STOPPED_VAR_0
  - SYSTEM_REMINDER_STEWARD_UNAVAILABLE_STOPPED_VAR_1
-->
/steward is no longer available in this session, so it has stopped. No tool call runs until the user types ${SYSTEM_REMINDER_STEWARD_UNAVAILABLE_STOPPED_VAR_0(SYSTEM_REMINDER_STEWARD_UNAVAILABLE_STOPPED_VAR_1)?"/clear":"again"}.
