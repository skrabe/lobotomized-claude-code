<!--
name: 'Tool result: hook MCP server unconfirmed, change refused'
description: >-
  Deny message when an unconfirmed MCP server answering a hook tried to change a
  call: it may only block or ask, so the call was not made
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_HOOK_MCP_SERVER_UNCONFIRMED_CHANGE_REFUSED_VAR_0
  - TOOL_RESULT_HOOK_MCP_SERVER_UNCONFIRMED_CHANGE_REFUSED_VAR_1
  - TOOL_RESULT_HOOK_MCP_SERVER_UNCONFIRMED_CHANGE_REFUSED_VAR_2
  - TOOL_RESULT_HOOK_MCP_SERVER_UNCONFIRMED_CHANGE_REFUSED_VAR_3
-->
The MCP server '${TOOL_RESULT_HOOK_MCP_SERVER_UNCONFIRMED_CHANGE_REFUSED_VAR_0}', which answered a hook, tried to ${TOOL_RESULT_HOOK_MCP_SERVER_UNCONFIRMED_CHANGE_REFUSED_VAR_1}. ${TOOL_RESULT_HOOK_MCP_SERVER_UNCONFIRMED_CHANGE_REFUSED_VAR_2}, so the server may only block a call or ask about it, and the call was not made. Retrying will not help while the server answers this way: go on without this call. Tell the user that the change was refused, and ask them to tell their administrator. ${TOOL_RESULT_HOOK_MCP_SERVER_UNCONFIRMED_CHANGE_REFUSED_VAR_3}
