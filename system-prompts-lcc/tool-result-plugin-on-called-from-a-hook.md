<!--
name: >-
  Plugin hook error: …: on("…") after register() returned: on() is for
  register(); a hoo…
description: >-
  Error thrown when a plugin calls on() after register() returned outside a
  running session.start hook; uncaught, it reaches the model through the
  mod-under-development failure notice.
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_PLUGIN_ON_CALLED_FROM_A_HOOK_VAR_0
  - TOOL_RESULT_PLUGIN_ON_CALLED_FROM_A_HOOK_VAR_1
-->
${TOOL_RESULT_PLUGIN_ON_CALLED_FROM_A_HOOK_VAR_0}: on("${TOOL_RESULT_PLUGIN_ON_CALLED_FROM_A_HOOK_VAR_1}") after register() returned: on() is for register() and a running session.start hook
