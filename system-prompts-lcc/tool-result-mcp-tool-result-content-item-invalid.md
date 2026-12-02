<!--
name: 'Tool result: MCP tool result has an invalid content item'
description: >-
  Error returned when an MCP tool's result holds a content item that is not
  valid: it is a server fault, and the tool may have run, so check before
  retrying
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_MCP_TOOL_RESULT_CONTENT_ITEM_INVALID_VAR_0
  - TOOL_RESULT_MCP_TOOL_RESULT_CONTENT_ITEM_INVALID_VAR_1
-->
The result of MCP tool "${TOOL_RESULT_MCP_TOOL_RESULT_CONTENT_ITEM_INVALID_VAR_0}" on server "${TOOL_RESULT_MCP_TOOL_RESULT_CONTENT_ITEM_INVALID_VAR_1}" was not read: an item of its content is not valid. This is a fault of the server. The tool may have run: check whether it did before running it again.
