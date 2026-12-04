<!--
name: 'Tool Result: ReadMcpResource hook-only server connector hint'
description: >-
  Tells the model a hook-only server's resources are unavailable and to use a
  connected claude.ai connector for the same service
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_READ_MCP_RESOURCE_HOOK_ONLY_SERVER_CONNECTOR_HINT_VAR_0
-->
Server "${TOOL_RESULT_READ_MCP_RESOURCE_HOOK_ONLY_SERVER_CONNECTOR_HINT_VAR_0.name}" runs only so that a hook can call it, so its resources are not available. If a claude.ai connector for the same service is connected, use that.
