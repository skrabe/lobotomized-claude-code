<!--
name: LSP server still starting
description: >-
  LSP tool error when the language server has not answered within the startup
  wait; suggests retrying or /reload-plugins.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_LSP_SERVER_STILL_STARTING_VAR_0
  - TOOL_RESULT_LSP_SERVER_STILL_STARTING_VAR_1
-->
LSP server '${TOOL_RESULT_LSP_SERVER_STILL_STARTING_VAR_0}' is still starting. It did not answer within ${TOOL_RESULT_LSP_SERVER_STILL_STARTING_VAR_1}ms. Try again later, or run /reload-plugins.
