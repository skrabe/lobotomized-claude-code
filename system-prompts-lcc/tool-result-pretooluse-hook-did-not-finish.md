<!--
name: 'Tool Result: PreToolUse hook did not finish'
description: >-
  Blocking error when a gating hook was cancelled or failed, saying what
  therefore happened to the call, followed by advice.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_PRETOOLUSE_HOOK_DID_NOT_FINISH_VAR_0
  - TOOL_RESULT_PRETOOLUSE_HOOK_DID_NOT_FINISH_VAR_1
  - TOOL_RESULT_PRETOOLUSE_HOOK_DID_NOT_FINISH_VAR_2
  - TOOL_RESULT_PRETOOLUSE_HOOK_DID_NOT_FINISH_VAR_3
-->
[${TOOL_RESULT_PRETOOLUSE_HOOK_DID_NOT_FINISH_VAR_0}]: the hook ${TOOL_RESULT_PRETOOLUSE_HOOK_DID_NOT_FINISH_VAR_1.outcome==="cancelled"?"did not finish":"failed"}, so ${TOOL_RESULT_PRETOOLUSE_HOOK_DID_NOT_FINISH_VAR_2}.
${TOOL_RESULT_PRETOOLUSE_HOOK_DID_NOT_FINISH_VAR_3.advice}
