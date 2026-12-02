<!--
name: 'Tool result: call not reviewed, conversation too long'
description: >-
  Deny message when a call was not reviewed because the conversation is too long
  for the safety check; compaction follows.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_AUTO_MODE_CLASSIFIER_CONVERSATION_TOO_LONG_NOT_REVIEWED_VAR_0
-->
${TOOL_RESULT_AUTO_MODE_CLASSIFIER_CONVERSATION_TOO_LONG_NOT_REVIEWED_VAR_0.name} was not reviewed and did not run. The conversation is too long for this session's safety check. That is not a judgment that the call is unsafe. The conversation will be compacted now if that is possible. If you still need this call after that, issue it again.
