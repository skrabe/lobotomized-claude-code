<!--
name: 'System Reminder: Deferred tools replaced no longer available'
description: >-
  Lists replaced tools that are no longer available and tells Claude not to call
  them
ccVersion: 2.1.328
variables:
  - SYSTEM_REMINDER_DEFERRED_TOOLS_REPLACED_NO_LONGER_AVAILABLE_VAR_0
  - SYSTEM_REMINDER_DEFERRED_TOOLS_REPLACED_NO_LONGER_AVAILABLE_VAR_1
-->
These tools are unavailable: ${SYSTEM_REMINDER_DEFERRED_TOOLS_REPLACED_NO_LONGER_AVAILABLE_VAR_0.map((SYSTEM_REMINDER_DEFERRED_TOOLS_REPLACED_NO_LONGER_AVAILABLE_VAR_1)=>SYSTEM_REMINDER_DEFERRED_TOOLS_REPLACED_NO_LONGER_AVAILABLE_VAR_1.name).join(", ")}.
