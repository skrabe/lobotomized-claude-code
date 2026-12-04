<!--
name: 'Skill: steward watch limits stay up'
description: >-
  Says the watch's limits stay up and Claude can only talk until the user types
  /steward stop or a message, or sends /clear
ccVersion: 2.1.336
variables:
  - SKILL_STEWARD_WATCH_LIMITS_STAY_UP_VAR_0
-->
 The watch's limits stay up: in this conversation Claude can only talk to you until you ${SKILL_STEWARD_WATCH_LIMITS_STAY_UP_VAR_0===void 0?"":`${SKILL_STEWARD_WATCH_LIMITS_STAY_UP_VAR_0}, or `}send /clear, which also clears it.
