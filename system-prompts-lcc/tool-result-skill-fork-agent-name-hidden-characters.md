<!--
name: 'Tool result: forked skill agent name hidden characters'
description: >-
  Skill tool error when the agent: line names no loaded agent and holds hidden
  or non-ASCII characters.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_SKILL_FORK_AGENT_NAME_HIDDEN_CHARACTERS_VAR_0
  - TOOL_RESULT_SKILL_FORK_AGENT_NAME_HIDDEN_CHARACTERS_VAR_1
  - TOOL_RESULT_SKILL_FORK_AGENT_NAME_HIDDEN_CHARACTERS_VAR_2
  - TOOL_RESULT_SKILL_FORK_AGENT_NAME_HIDDEN_CHARACTERS_VAR_3
-->
Skill ${TOOL_RESULT_SKILL_FORK_AGENT_NAME_HIDDEN_CHARACTERS_VAR_0(TOOL_RESULT_SKILL_FORK_AGENT_NAME_HIDDEN_CHARACTERS_VAR_1.name)} did not run: its 'agent:' line names '${TOOL_RESULT_SKILL_FORK_AGENT_NAME_HIDDEN_CHARACTERS_VAR_0(TOOL_RESULT_SKILL_FORK_AGENT_NAME_HIDDEN_CHARACTERS_VAR_2)}' (spelled out: '${TOOL_RESULT_SKILL_FORK_AGENT_NAME_HIDDEN_CHARACTERS_VAR_0(TOOL_RESULT_SKILL_FORK_AGENT_NAME_HIDDEN_CHARACTERS_VAR_3(TOOL_RESULT_SKILL_FORK_AGENT_NAME_HIDDEN_CHARACTERS_VAR_2))}'), which matches no loaded agent and holds a hidden or non-ASCII character (\\u{…} marks each such character). Correct that line or load that agent. For a plugin's skill, update the plugin or ask its author to.
