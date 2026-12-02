<!--
name: 'Tool result: plugin $.session.load turn running'
description: >-
  Error thrown to plugin code when $.session.load is called while a turn is
  running; the conversation is swapped only between turns.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_PLUGIN_SESSION_LOAD_TURN_RUNNING_VAR_0
  - TOOL_RESULT_PLUGIN_SESSION_LOAD_TURN_RUNNING_VAR_1
-->
${TOOL_RESULT_PLUGIN_SESSION_LOAD_TURN_RUNNING_VAR_0}a turn is running (${TOOL_RESULT_PLUGIN_SESSION_LOAD_TURN_RUNNING_VAR_1.turnId}); the conversation is swapped between turns, so call it from turn.complete or later
