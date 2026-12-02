<!--
name: 'Skill: Steward tools blocked until stop'
description: >-
  Clause saying Claude can't run tools in this session until the user stops the
  watch or runs /clear
ccVersion: 2.1.334
variables:
  - SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_0
  - SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_1
  - SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_2
  - SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_3
-->
 Until you ${SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_0&&!SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_1()?"do that, or ":""}send ${SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_2.runsNoTool?"":`${SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_1()?"/steward stop":SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_3(SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_2.binding)} or `}/clear, Claude can't run tools in this session.
