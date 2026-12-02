<!--
name: 'Local Command: Session State Write Failed'
description: >-
  Error that a background session's v5 state record could not be written,
  surfaced through /fork and /background.
ccVersion: 2.1.334
variables:
  - LOCAL_COMMAND_SESSION_STATE_WRITE_FAILED_VAR_0
  - LOCAL_COMMAND_SESSION_STATE_WRITE_FAILED_VAR_1
-->
[jobs] v5 state write failed: ${LOCAL_COMMAND_SESSION_STATE_WRITE_FAILED_VAR_0(LOCAL_COMMAND_SESSION_STATE_WRITE_FAILED_VAR_1.error)}
