<!--
name: 'Enable: Claude in Chrome needs no enabling'
description: >-
  Claude in Chrome needs no enabling; use its tools or tell the user it is
  unavailable.
ccVersion: 2.1.340
variables:
  - TOOL_RESULT_ENABLE_MCP_CLAUDE_IN_CHROME_VAR_0
  - TOOL_RESULT_ENABLE_MCP_CLAUDE_IN_CHROME_VAR_1
-->
Claude in Chrome needs no enabling: its tools are the ones whose names contain claude-in-chrome or Claude_in_Chrome. Any of them that was announced as available through ${TOOL_RESULT_ENABLE_MCP_CLAUDE_IN_CHROME_VAR_0}. ${TOOL_RESULT_ENABLE_MCP_CLAUDE_IN_CHROME_VAR_1} call (for example, query "select:<name>[,<name>...]"), and use them once that result has come back, not in the same reply. If no tool with such a name is in your list or was announced, or you have since been told that they are no longer available, do not call or load one. That applies to those tools only. If you have no browser tool of any kind, tell the user in one plain sentence that you can't use Claude in Chrome in this chat right now, and continue with what you can do here. You don't know the cause: don't say that Chrome or its extension isn't connected, and suggest no steps or settings for Claude in Chrome.
