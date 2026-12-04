<!--
name: 'Tool result: steward watch session stays limited'
description: >-
  Clause saying until /steward stop or a typed line or /clear, the session stays
  under the watch's limits
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_STEWARD_WATCH_SESSION_STAYS_LIMITED_VAR_0
  - TOOL_RESULT_STEWARD_WATCH_SESSION_STAYS_LIMITED_VAR_1
  - TOOL_RESULT_STEWARD_WATCH_SESSION_STAYS_LIMITED_VAR_2
-->
 Until ${TOOL_RESULT_STEWARD_WATCH_SESSION_STAYS_LIMITED_VAR_0()?"/steward stop is typed at the computer or /clear is sent":`${TOOL_RESULT_STEWARD_WATCH_SESSION_STAYS_LIMITED_VAR_1(TOOL_RESULT_STEWARD_WATCH_SESSION_STAYS_LIMITED_VAR_2)} or /clear is typed`}, this session stays under the watch's limits.
