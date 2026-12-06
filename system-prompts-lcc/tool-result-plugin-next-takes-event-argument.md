<!--
name: 'Plugin hook error: …: next() takes the event''s argument'
description: >-
  Error thrown inside a running plugin hook when next() is called without the
  event object; uncaught, it reaches the model through the mod-under-development
  failure notice.
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_PLUGIN_NEXT_TAKES_EVENT_ARGUMENT_VAR_0
-->
${TOOL_RESULT_PLUGIN_NEXT_TAKES_EVENT_ARGUMENT_VAR_0}: next() takes the event's argument: next(e) passes it on, next({ ...e, x }) rewrites it
