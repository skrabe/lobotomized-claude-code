<!--
name: 'Tool Result: HTTP hook sandbox port blocked'
description: >-
  HTTP hook error: the sandbox blocks the hook's port because the session proxy
  may use it; move the hook to another port.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_HTTP_HOOK_SANDBOX_PORT_BLOCKED_VAR_0
  - TOOL_RESULT_HTTP_HOOK_SANDBOX_PORT_BLOCKED_VAR_1
-->
The sandbox blocks port ${TOOL_RESULT_HTTP_HOOK_SANDBOX_PORT_BLOCKED_VAR_0||(TOOL_RESULT_HTTP_HOOK_SANDBOX_PORT_BLOCKED_VAR_1==="https:"?443:80)} because this session's proxy may use it. Move the hook to another port.
