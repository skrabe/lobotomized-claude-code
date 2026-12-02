<!--
name: 'Tool result: forked skill plugin agent not loaded'
description: Skill tool error when the skill's own plugin agent is not loaded.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_SKILL_FORK_PLUGIN_AGENT_NOT_LOADED_VAR_0
  - TOOL_RESULT_SKILL_FORK_PLUGIN_AGENT_NOT_LOADED_VAR_1
  - TOOL_RESULT_SKILL_FORK_PLUGIN_AGENT_NOT_LOADED_VAR_2
-->
Skill ${TOOL_RESULT_SKILL_FORK_PLUGIN_AGENT_NOT_LOADED_VAR_0} did not run: it needs its plugin's agent '${TOOL_RESULT_SKILL_FORK_PLUGIN_AGENT_NOT_LOADED_VAR_1(TOOL_RESULT_SKILL_FORK_PLUGIN_AGENT_NOT_LOADED_VAR_2)}', which is not loaded, and it won't run on a different agent. Run /reload-plugins, then update or reinstall the plugin if it still fails.
