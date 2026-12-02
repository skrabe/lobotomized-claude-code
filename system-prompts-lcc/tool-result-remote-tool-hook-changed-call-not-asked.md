<!--
name: 'Tool result: Remote tool call changed by hook, not asked'
description: >-
  Error result when a hook changed a remote tool call that needed asking, so the
  host was not contacted
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_REMOTE_TOOL_HOOK_CHANGED_CALL_NOT_ASKED_VAR_0
  - TOOL_RESULT_REMOTE_TOOL_HOOK_CHANGED_CALL_NOT_ASKED_VAR_1
-->
${TOOL_RESULT_REMOTE_TOOL_HOOK_CHANGED_CALL_NOT_ASKED_VAR_0.ask} A hook changed this call, and nobody was asked about the changed one. ${TOOL_RESULT_REMOTE_TOOL_HOOK_CHANGED_CALL_NOT_ASKED_VAR_1.name} was not contacted.
