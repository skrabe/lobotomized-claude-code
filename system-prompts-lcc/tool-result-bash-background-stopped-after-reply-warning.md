<!--
name: 'Tool Result: Bash background stopped-after-reply warning'
description: >-
  Background command result note that Claude is notified if it exits while
  working, but after the reply may not hear of it and it will likely be stopped,
  so wait for it if the result is needed
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_BASH_BACKGROUND_STOPPED_AFTER_REPLY_WARNING_VAR_0
-->
If it exits while you are still working you will be notified. After your reply you may not hear of it until the user writes again, and it will likely be stopped a few minutes later, so if ${TOOL_RESULT_BASH_BACKGROUND_STOPPED_AFTER_REPLY_WARNING_VAR_0?"it must finish or ":""}you need its result, wait for it before you reply.
