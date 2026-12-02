<!--
name: 'Tool Result: MCP redial claude.ai proxy overloaded'
description: >-
  Tells Claude the claude.ai proxy in front of an MCP server refused with 429
  and when a call can retry
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_MCP_REDIAL_PROXY_OVERLOADED_VAR_0
  - TOOL_RESULT_MCP_REDIAL_PROXY_OVERLOADED_VAR_1
  - TOOL_RESULT_MCP_REDIAL_PROXY_OVERLOADED_VAR_2
-->
Claude Code tried to connect to ${TOOL_RESULT_MCP_REDIAL_PROXY_OVERLOADED_VAR_0} again, and the claude.ai proxy in front of it is overloaded and refused (429). A call or search can try again in ${TOOL_RESULT_MCP_REDIAL_PROXY_OVERLOADED_VAR_1} s. ${TOOL_RESULT_MCP_REDIAL_PROXY_OVERLOADED_VAR_2}
