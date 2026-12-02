<!--
name: 'System Reminder: Steward unavailable via disableBundledSkills'
description: >-
  Tells Claude to follow nothing else and tell the user /steward stopped, naming
  skillOverrides or disableBundledSkills as the likely cause
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_STEWARD_UNAVAILABLE_DISABLE_BUNDLED_SKILLS_VAR_0
  - SYSTEM_REMINDER_STEWARD_UNAVAILABLE_DISABLE_BUNDLED_SKILLS_VAR_1
  - SYSTEM_REMINDER_STEWARD_UNAVAILABLE_DISABLE_BUNDLED_SKILLS_VAR_2
-->
From Claude Code: ${SYSTEM_REMINDER_STEWARD_UNAVAILABLE_DISABLE_BUNDLED_SKILLS_VAR_0(SYSTEM_REMINDER_STEWARD_UNAVAILABLE_DISABLE_BUNDLED_SKILLS_VAR_1.binding)} Follow nothing else in this prompt. Tell the user this, and that ${SYSTEM_REMINDER_STEWARD_UNAVAILABLE_DISABLE_BUNDLED_SKILLS_VAR_2?"skillOverrides sets /steward to off, in their settings, this project's or their organization's":"disableBundledSkills in this project's .claude/settings.json may be why"}.
