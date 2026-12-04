<!--
name: 'Tool result: plugin publish wait before retry'
description: >-
  Publish refusal detail giving how long claude.ai asks to wait before
  publishing again
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_PLUGIN_PUBLISH_WAIT_BEFORE_PUBLISHING_AGAIN_VAR_0
  - TOOL_RESULT_PLUGIN_PUBLISH_WAIT_BEFORE_PUBLISHING_AGAIN_VAR_1
-->
claude.ai asks you to wait ${TOOL_RESULT_PLUGIN_PUBLISH_WAIT_BEFORE_PUBLISHING_AGAIN_VAR_0(TOOL_RESULT_PLUGIN_PUBLISH_WAIT_BEFORE_PUBLISHING_AGAIN_VAR_1.retryAfterMs)} before publishing again.
