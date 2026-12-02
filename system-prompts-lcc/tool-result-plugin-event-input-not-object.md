<!--
name: 'Tool Result: Plugin Event Input Not Object'
description: >-
  Refusal of a plugin's $.<event> call whose input is not an object although
  hooks on that event take one; names the hooks and asks for an object.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_PLUGIN_EVENT_INPUT_NOT_OBJECT_VAR_0
  - TOOL_RESULT_PLUGIN_EVENT_INPUT_NOT_OBJECT_VAR_1
  - TOOL_RESULT_PLUGIN_EVENT_INPUT_NOT_OBJECT_VAR_2
  - TOOL_RESULT_PLUGIN_EVENT_INPUT_NOT_OBJECT_VAR_3
-->
${TOOL_RESULT_PLUGIN_EVENT_INPUT_NOT_OBJECT_VAR_0.plugin}: $.${TOOL_RESULT_PLUGIN_EVENT_INPUT_NOT_OBJECT_VAR_1}: its input is no object, which the hooks on it (${TOOL_RESULT_PLUGIN_EVENT_INPUT_NOT_OBJECT_VAR_2.map((TOOL_RESULT_PLUGIN_EVENT_INPUT_NOT_OBJECT_VAR_3)=>TOOL_RESULT_PLUGIN_EVENT_INPUT_NOT_OBJECT_VAR_3.name).join(", ")}) take as e; pass one
