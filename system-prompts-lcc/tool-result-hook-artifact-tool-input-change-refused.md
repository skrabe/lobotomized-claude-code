<!--
name: 'Tool Result: Hook Artifact tool input change refused'
description: >-
  Refusal when a hook for the built-in Artifact tools tried to change an MCP
  call's input; the call was not made and explains how to match and rewrite the
  MCP tool instead.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_HOOK_ARTIFACT_TOOL_INPUT_CHANGE_REFUSED_VAR_0
  - TOOL_RESULT_HOOK_ARTIFACT_TOOL_INPUT_CHANGE_REFUSED_VAR_1
  - TOOL_RESULT_HOOK_ARTIFACT_TOOL_INPUT_CHANGE_REFUSED_VAR_2
  - TOOL_RESULT_HOOK_ARTIFACT_TOOL_INPUT_CHANGE_REFUSED_VAR_3
-->
A hook for the built-in Artifact tools tried to change this call's input, which can't be applied to ${TOOL_RESULT_HOOK_ARTIFACT_TOOL_INPUT_CHANGE_REFUSED_VAR_0.tool_name}. The call wasn't made, and retrying won't help. To change these calls, add ${TOOL_RESULT_HOOK_ARTIFACT_TOOL_INPUT_CHANGE_REFUSED_VAR_1(TOOL_RESULT_HOOK_ARTIFACT_TOOL_INPUT_CHANGE_REFUSED_VAR_2(TOOL_RESULT_HOOK_ARTIFACT_TOOL_INPUT_CHANGE_REFUSED_VAR_0.tool_name)?.TOOL_RESULT_HOOK_ARTIFACT_TOOL_INPUT_CHANGE_REFUSED_VAR_3??"")}.* to the hook's matcher, with no \`if\` on a built-in tool, and rewrite the MCP tool's own input.
