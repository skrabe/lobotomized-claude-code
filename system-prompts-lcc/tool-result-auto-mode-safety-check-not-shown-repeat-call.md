<!--
name: 'Tool Result: auto mode safety check no verdict, repeat call'
description: >-
  Deny message saying the safety check gave no verdict and the identical call
  should be repeated once so it can be reviewed
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_AUTO_MODE_SAFETY_CHECK_NOT_SHOWN_REPEAT_CALL_VAR_0
  - TOOL_RESULT_AUTO_MODE_SAFETY_CHECK_NOT_SHOWN_REPEAT_CALL_VAR_1
-->
${TOOL_RESULT_AUTO_MODE_SAFETY_CHECK_NOT_SHOWN_REPEAT_CALL_VAR_0.name} did not run. This session's safety check gave no verdict ${TOOL_RESULT_AUTO_MODE_SAFETY_CHECK_NOT_SHOWN_REPEAT_CALL_VAR_1?"on this call":"because it was not shown this call"}. That is not a judgment that the call is unsafe. Repeat the identical ${TOOL_RESULT_AUTO_MODE_SAFETY_CHECK_NOT_SHOWN_REPEAT_CALL_VAR_0.name} call once now so that the check can review it.
