<!--
name: 'Skill: Steward watch still on, type stop'
description: >-
  Says the watch is still on and can only be ended by typing the stop command at
  this session's own prompt (Esc also, when available).
ccVersion: 2.1.336
variables:
  - SKILL_STEWARD_WATCH_STILL_ON_TYPE_STOP_VAR_0
  - SKILL_STEWARD_WATCH_STILL_ON_TYPE_STOP_VAR_5
  - SKILL_STEWARD_WATCH_STILL_ON_TYPE_STOP_VAR_6
  - SKILL_STEWARD_WATCH_STILL_ON_TYPE_STOP_VAR_1
  - SKILL_STEWARD_WATCH_STILL_ON_TYPE_STOP_VAR_2
-->
The watch is still on. To end it, type ${SKILL_STEWARD_WATCH_STILL_ON_TYPE_STOP_VAR_0} yourself at this session's own prompt, on the computer that runs it${SKILL_STEWARD_WATCH_STILL_ON_TYPE_STOP_VAR_5()?`, or send /${SKILL_STEWARD_WATCH_STILL_ON_TYPE_STOP_VAR_6} stop over remote control from your own Claude app`:""}. It doesn't count if Claude, a chat relay, or a program sends it.${!SKILL_STEWARD_WATCH_STILL_ON_TYPE_STOP_VAR_1()&&SKILL_STEWARD_WATCH_STILL_ON_TYPE_STOP_VAR_2()?" Esc ends the watch too.":""}
