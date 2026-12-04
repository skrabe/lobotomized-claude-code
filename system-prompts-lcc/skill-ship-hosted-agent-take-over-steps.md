<!--
name: 'Skill: Ship hosted agent take-over steps'
description: Gives the steps to take over a pull request from the hosted agent then pull
ccVersion: 2.1.336
variables:
  - SKILL_SHIP_HOSTED_AGENT_TAKE_OVER_STEPS_VAR_0
  - SKILL_SHIP_HOSTED_AGENT_TAKE_OVER_STEPS_VAR_1
  - SKILL_SHIP_HOSTED_AGENT_TAKE_OVER_STEPS_VAR_2
  - SKILL_SHIP_HOSTED_AGENT_TAKE_OVER_STEPS_VAR_3
  - SKILL_SHIP_HOSTED_AGENT_TAKE_OVER_STEPS_VAR_4
  - SKILL_SHIP_HOSTED_AGENT_TAKE_OVER_STEPS_VAR_5
  - SKILL_SHIP_HOSTED_AGENT_TAKE_OVER_STEPS_VAR_6
-->
${SKILL_SHIP_HOSTED_AGENT_TAKE_OVER_STEPS_VAR_0}${SKILL_SHIP_HOSTED_AGENT_TAKE_OVER_STEPS_VAR_1===void 0?"take that label off on GitHub":SKILL_SHIP_HOSTED_AGENT_TAKE_OVER_STEPS_VAR_2?`comment "@claude steward stop" on the pull request, wait for PR Steward to reply that it has stopped (if no reply comes within a minute, take off any ${SKILL_SHIP_HOSTED_AGENT_TAKE_OVER_STEPS_VAR_3} labels still on)`:`run gh pr edit ${SKILL_SHIP_HOSTED_AGENT_TAKE_OVER_STEPS_VAR_4} --remove-label ${SKILL_SHIP_HOSTED_AGENT_TAKE_OVER_STEPS_VAR_1}`}, then run git pull ${SKILL_SHIP_HOSTED_AGENT_TAKE_OVER_STEPS_VAR_5} ${SKILL_SHIP_HOSTED_AGENT_TAKE_OVER_STEPS_VAR_6}
