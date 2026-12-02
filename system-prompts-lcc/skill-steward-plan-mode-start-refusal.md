<!--
name: 'Skill: Steward plan mode start refusal'
description: >-
  Refusal when /steward or /ship is run in plan mode: leave plan mode, then run
  it again
ccVersion: 2.1.334
variables:
  - SKILL_STEWARD_PLAN_MODE_START_REFUSAL_VAR_0
  - SKILL_STEWARD_PLAN_MODE_START_REFUSAL_VAR_1
  - SKILL_STEWARD_PLAN_MODE_START_REFUSAL_VAR_2
-->
${SKILL_STEWARD_PLAN_MODE_START_REFUSAL_VAR_0} didn't start: this session is in plan mode, and ${SKILL_STEWARD_PLAN_MODE_START_REFUSAL_VAR_1?`${SKILL_STEWARD_PLAN_MODE_START_REFUSAL_VAR_0} can commit, push, and open a pull request`:"a watch commits and pushes"}. Nothing changed. Leave plan mode${SKILL_STEWARD_PLAN_MODE_START_REFUSAL_VAR_2()?"":" (Shift+Tab)"}, then run ${SKILL_STEWARD_PLAN_MODE_START_REFUSAL_VAR_0} again.
