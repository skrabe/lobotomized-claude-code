<!--
name: 'Plugin hook error: session.append name not scanned'
description: >-
  Refusal reason when a hooks module's $.session.append message name is not a
  <plugin>.<name> its scan lists; embedded in the $.op refused error.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_PLUGIN_SESSION_APPEND_NAME_NOT_IN_SCAN_VAR_0
  - TOOL_RESULT_PLUGIN_SESSION_APPEND_NAME_NOT_IN_SCAN_VAR_1
  - TOOL_RESULT_PLUGIN_SESSION_APPEND_NAME_NOT_IN_SCAN_VAR_2
  - TOOL_RESULT_PLUGIN_SESSION_APPEND_NAME_NOT_IN_SCAN_VAR_3
-->
the name ${TOOL_RESULT_PLUGIN_SESSION_APPEND_NAME_NOT_IN_SCAN_VAR_0(TOOL_RESULT_PLUGIN_SESSION_APPEND_NAME_NOT_IN_SCAN_VAR_1)} is no "${TOOL_RESULT_PLUGIN_SESSION_APPEND_NAME_NOT_IN_SCAN_VAR_2}.<name>" its hooks module writes in a $.session.append({ message: { name } }) call (host rule; the scan lists ${TOOL_RESULT_PLUGIN_SESSION_APPEND_NAME_NOT_IN_SCAN_VAR_3.join(", ")||"nothing"})
