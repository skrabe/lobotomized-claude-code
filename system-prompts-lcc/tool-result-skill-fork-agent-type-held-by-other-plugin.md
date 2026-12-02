<!--
name: 'Tool result: forked skill agent type held by other plugin'
description: Skill tool error when another plugin holds the skill's agent type.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_SKILL_FORK_AGENT_TYPE_HELD_BY_OTHER_PLUGIN_VAR_0
  - TOOL_RESULT_SKILL_FORK_AGENT_TYPE_HELD_BY_OTHER_PLUGIN_VAR_1
  - TOOL_RESULT_SKILL_FORK_AGENT_TYPE_HELD_BY_OTHER_PLUGIN_VAR_2
-->
Skill ${TOOL_RESULT_SKILL_FORK_AGENT_TYPE_HELD_BY_OTHER_PLUGIN_VAR_0} did not run: a different plugin holds its agent type '${TOOL_RESULT_SKILL_FORK_AGENT_TYPE_HELD_BY_OTHER_PLUGIN_VAR_1(TOOL_RESULT_SKILL_FORK_AGENT_TYPE_HELD_BY_OTHER_PLUGIN_VAR_2)}', and its own plugin's agent could not be found. Disable the other plugin, or update or reinstall the plugin that ships ${TOOL_RESULT_SKILL_FORK_AGENT_TYPE_HELD_BY_OTHER_PLUGIN_VAR_0}.
