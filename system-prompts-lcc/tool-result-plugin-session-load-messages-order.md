<!--
name: 'Plugin hook error: $.session.load messages order'
description: >-
  Host check refusal when session.load messages are out of order (handle rows
  first, then text-only user rows).
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_PLUGIN_SESSION_LOAD_MESSAGES_ORDER_VAR_0
-->
takes no messages[${TOOL_RESULT_PLUGIN_SESSION_LOAD_MESSAGES_ORDER_VAR_0}]: the rows with a handle come first, then user rows of text alone
