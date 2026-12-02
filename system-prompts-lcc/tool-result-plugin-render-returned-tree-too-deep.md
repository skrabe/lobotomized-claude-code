<!--
name: 'Plugin hook error: render returned Ask/CommandRow tree too large'
description: >-
  Refusal of a render hook's unvouched Ask or CommandRow tree past half the
  depth or value limit.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_PLUGIN_RENDER_RETURNED_TREE_TOO_DEEP_VAR_0
  - TOOL_RESULT_PLUGIN_RENDER_RETURNED_TREE_TOO_DEEP_VAR_1
  - TOOL_RESULT_PLUGIN_RENDER_RETURNED_TREE_TOO_DEEP_VAR_2
-->
${TOOL_RESULT_PLUGIN_RENDER_RETURNED_TREE_TOO_DEEP_VAR_0}: returned ${TOOL_RESULT_PLUGIN_RENDER_RETURNED_TREE_TOO_DEEP_VAR_1.component==="Ask"?"an Ask":"a CommandRow"} tree past half a tree's depth or ${TOOL_RESULT_PLUGIN_RENDER_RETURNED_TREE_TOO_DEEP_VAR_2/2} values
