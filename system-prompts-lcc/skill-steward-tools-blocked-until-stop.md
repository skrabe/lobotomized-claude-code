<!--
name: 'Skill: Steward tools blocked until stop'
description: >-
  Clause saying that until the user stops the watch or runs /clear, Claude can
  only talk to the user in this conversation
ccVersion: 2.1.336
variables:
  - SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_0
  - SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_1
  - SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_2
  - SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_3
  - SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_4
-->
 Until you ${SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_0&&!SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_1()?"do that, or ":""}${SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_2.runsNoTool?"":SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_3()?"type /steward stop at the computer or ":`send ${SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_1()?"/steward stop":SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_4(SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_2.binding)} or `}${SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_2.runsNoTool||SKILL_STEWARD_TOOLS_BLOCKED_UNTIL_STOP_VAR_3()?"send ":""}/clear, Claude can only talk to you in this conversation.
