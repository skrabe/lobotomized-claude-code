<!--
name: 'System Reminder: Steward stopped by skillOverrides off'
description: >-
  Says the watch stopped because skillOverrides sets /steward to off, and how to
  remove that entry
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_STEWARD_STOPPED_SKILL_OVERRIDES_OFF_VAR_0
  - SYSTEM_REMINDER_STEWARD_STOPPED_SKILL_OVERRIDES_OFF_VAR_1
  - SYSTEM_REMINDER_STEWARD_STOPPED_SKILL_OVERRIDES_OFF_VAR_2
-->
Stopped watching ${SYSTEM_REMINDER_STEWARD_STOPPED_SKILL_OVERRIDES_OFF_VAR_0(SYSTEM_REMINDER_STEWARD_STOPPED_SKILL_OVERRIDES_OFF_VAR_1.binding)}, because /steward is set to off in skillOverrides. Remove that entry from your settings or this project's, then run /steward again. If your organization set it, only your admin can remove it.${SYSTEM_REMINDER_STEWARD_STOPPED_SKILL_OVERRIDES_OFF_VAR_2(SYSTEM_REMINDER_STEWARD_STOPPED_SKILL_OVERRIDES_OFF_VAR_1.binding)?" Until then Claude can't run tools in this session, unless you type /clear, which also clears the conversation.":""}
