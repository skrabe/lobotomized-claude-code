<!--
name: LSP server init timed out
description: >-
  LSP error message when the server times out during initialization, suggesting
  raising startupTimeout.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_LSP_SERVER_INIT_TIMED_OUT_VAR_0
  - TOOL_RESULT_LSP_SERVER_INIT_TIMED_OUT_VAR_1
-->
LSP server '${TOOL_RESULT_LSP_SERVER_INIT_TIMED_OUT_VAR_0}' timed out after ${TOOL_RESULT_LSP_SERVER_INIT_TIMED_OUT_VAR_1}ms during initialization. If it needs longer, raise startupTimeout in the plugin's LSP config.
