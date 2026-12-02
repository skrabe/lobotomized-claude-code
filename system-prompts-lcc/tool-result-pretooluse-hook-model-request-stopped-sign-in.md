<!--
name: 'Tool Result: PreToolUse hook model request stopped by sign-in'
description: >-
  Blocking error when a PreToolUse hook could not check a call because its model
  request was stopped by the session's sign-in or allowedProviders; retry once,
  then tell the user.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_PRETOOLUSE_HOOK_MODEL_REQUEST_STOPPED_SIGN_IN_VAR_0
-->
[${TOOL_RESULT_PRETOOLUSE_HOOK_MODEL_REQUEST_STOPPED_SIGN_IN_VAR_0}]: Blocked: this call was not run, because the hook could not check it. The hook's request to the model was stopped because of this session's sign-in or the allowedProviders setting. Try the call once more. If it's blocked again, tell the user. They or their administrator may need to fix any sign-in or provider setting at fault, then restart Claude Code. Claude shouldn't change the hook, the sign-in, or those settings.
