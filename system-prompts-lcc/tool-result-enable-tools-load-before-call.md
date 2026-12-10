<!--
name: 'Enable: load announced tools first'
description: Announced tools must be loaded through ToolSearch before calling.
ccVersion: 2.1.340
variables:
  - TOOL_RESULT_ENABLE_TOOLS_LOAD_BEFORE_CALL_VAR_0
-->
__computer_ tools; there is no separate enable step. Any of them that was announced as available through ${TOOL_RESULT_ENABLE_TOOLS_LOAD_BEFORE_CALL_VAR_0} must be loaded before you call it, unless ${TOOL_RESULT_ENABLE_TOOLS_LOAD_BEFORE_CALL_VAR_0} has loaded it since
