<!--
name: 'Plugin hook error: on() for a register-only event in a session.start hook'
description: >-
  Error thrown when a running session.start hook calls on() for an event that
  only register() may hook; uncaught, it reaches the model like other plugin
  hook errors
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_PLUGIN_ON_REGISTER_ONLY_EVENT_IN_SESSION_START_HOOK_VAR_0
  - TOOL_RESULT_PLUGIN_ON_REGISTER_ONLY_EVENT_IN_SESSION_START_HOOK_VAR_1
  - TOOL_RESULT_PLUGIN_ON_REGISTER_ONLY_EVENT_IN_SESSION_START_HOOK_VAR_2
-->
${TOOL_RESULT_PLUGIN_ON_REGISTER_ONLY_EVENT_IN_SESSION_START_HOOK_VAR_0}: on("${TOOL_RESULT_PLUGIN_ON_REGISTER_ONLY_EVENT_IN_SESSION_START_HOOK_VAR_1}") in a session.start hook: a hook on ${TOOL_RESULT_PLUGIN_ON_REGISTER_ONLY_EVENT_IN_SESSION_START_HOOK_VAR_2} is for register()
