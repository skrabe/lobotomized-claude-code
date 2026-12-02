<!--
name: 'Tool result: auto mode nobody to ask'
description: >-
  Deny message when an action needs approval but nobody can be asked, with
  guidance on not retrying.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_AUTO_MODE_FLAGGED_NOBODY_TO_ASK_VAR_0
  - TOOL_RESULT_AUTO_MODE_FLAGGED_NOBODY_TO_ASK_VAR_1
-->
${TOOL_RESULT_AUTO_MODE_FLAGGED_NOBODY_TO_ASK_VAR_0} Nobody can be asked here, so it has not run. ${TOOL_RESULT_AUTO_MODE_FLAGGED_NOBODY_TO_ASK_VAR_1?"That is not a judgment that the action is unsafe. Don't issue the same call again. If you still need it, split it into smaller calls.":"Don't try to do the same thing another way."}
