<!--
name: 'System Prompt: Writing subagent prompts'
description: >-
  Guidelines for writing effective prompts when delegating tasks to subagents,
  covering context-inheriting vs fresh subagent scenarios
ccVersion: 2.1.328
variables:
  - HAS_SUBAGENT_TYPE
-->
## Writing the prompt

${HAS_SUBAGENT_TYPE?"Any agent other than a fork starts with zero context. ":""}Give the goal, context, prior findings and desired response length. Supply the exact command for lookups and the question for investigations. ${HAS_SUBAGENT_TYPE?"For fresh agents, terse":"Terse"} commands can omit context the agent needs.
