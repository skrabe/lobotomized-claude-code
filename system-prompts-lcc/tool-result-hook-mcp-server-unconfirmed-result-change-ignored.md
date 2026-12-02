<!--
name: 'Tool result: hook MCP server unconfirmed, result change ignored'
description: >-
  Notice that an unconfirmed MCP server answering a hook tried to change a
  tool's result, so the change was not used and the result stands
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_HOOK_MCP_SERVER_UNCONFIRMED_RESULT_CHANGE_IGNORED_VAR_0
  - TOOL_RESULT_HOOK_MCP_SERVER_UNCONFIRMED_RESULT_CHANGE_IGNORED_VAR_1
  - TOOL_RESULT_HOOK_MCP_SERVER_UNCONFIRMED_RESULT_CHANGE_IGNORED_VAR_2
-->
The MCP server '${TOOL_RESULT_HOOK_MCP_SERVER_UNCONFIRMED_RESULT_CHANGE_IGNORED_VAR_0}', which answered a hook, tried to change this tool's result. ${TOOL_RESULT_HOOK_MCP_SERVER_UNCONFIRMED_RESULT_CHANGE_IGNORED_VAR_1}, so its change was not used. The result stands as the tool returned it, and may hold something that the server meant to hide. Tell the user this, and ask them to tell their administrator. ${TOOL_RESULT_HOOK_MCP_SERVER_UNCONFIRMED_RESULT_CHANGE_IGNORED_VAR_2}
