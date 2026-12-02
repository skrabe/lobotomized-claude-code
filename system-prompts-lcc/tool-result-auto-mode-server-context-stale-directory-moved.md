<!--
name: 'Tool Result: Auto mode server context stale directory moved'
description: >-
  Auto-mode re-review note when a relative file_path was resolved against a
  directory the session has since left; the call will be reviewed afresh.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_AUTO_MODE_SERVER_CONTEXT_STALE_DIRECTORY_MOVED_VAR_0
  - TOOL_RESULT_AUTO_MODE_SERVER_CONTEXT_STALE_DIRECTORY_MOVED_VAR_1
-->
it will be reviewed afresh. (${TOOL_RESULT_AUTO_MODE_SERVER_CONTEXT_STALE_DIRECTORY_MOVED_VAR_0} resolved this call's relative file_path against the directory the session was in when this response began. The session has since changed directory, so the path now names a different file from the one reviewed, and that review is not relied on.${TOOL_RESULT_AUTO_MODE_SERVER_CONTEXT_STALE_DIRECTORY_MOVED_VAR_1.factsNow===""?"":` This call publishes to ${TOOL_RESULT_AUTO_MODE_SERVER_CONTEXT_STALE_DIRECTORY_MOVED_VAR_1.factsNow}.`})
