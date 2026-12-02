<!--
name: 'Tool Result: MCP redial too soon'
description: >-
  Says an MCP server did not connect when last tried and will not be retried for
  some seconds, with optional guidance
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_MCP_REDIAL_TOO_SOON_VAR_0
  - TOOL_RESULT_MCP_REDIAL_TOO_SOON_VAR_1
  - TOOL_RESULT_MCP_REDIAL_TOO_SOON_VAR_2
  - TOOL_RESULT_MCP_REDIAL_TOO_SOON_VAR_3
-->
${TOOL_RESULT_MCP_REDIAL_TOO_SOON_VAR_0} did not connect when it was last tried, and is not tried again for ${TOOL_RESULT_MCP_REDIAL_TOO_SOON_VAR_1} s.${TOOL_RESULT_MCP_REDIAL_TOO_SOON_VAR_2?` ${TOOL_RESULT_MCP_REDIAL_TOO_SOON_VAR_3}`:""}
