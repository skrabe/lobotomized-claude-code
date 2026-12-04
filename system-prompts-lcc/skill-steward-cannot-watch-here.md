<!--
name: 'Skill: Steward cannot watch here'
description: >-
  Says a pull request cannot be watched here and, in bypass mode, to switch
  permission mode first
ccVersion: 2.1.336
variables:
  - SKILL_STEWARD_CANNOT_WATCH_HERE_VAR_0
  - SKILL_STEWARD_CANNOT_WATCH_HERE_VAR_1
  - SKILL_STEWARD_CANNOT_WATCH_HERE_VAR_2
  - SKILL_STEWARD_CANNOT_WATCH_HERE_VAR_3
-->
I can't watch a pull request here: ${SKILL_STEWARD_CANNOT_WATCH_HERE_VAR_0}.${SKILL_STEWARD_CANNOT_WATCH_HERE_VAR_1.mode==="bypassPermissions"?` Switch to another permission mode${SKILL_STEWARD_CANNOT_WATCH_HERE_VAR_2()?"":" (Shift+Tab)"} first. ${SKILL_STEWARD_CANNOT_WATCH_HERE_VAR_3}`:""}
