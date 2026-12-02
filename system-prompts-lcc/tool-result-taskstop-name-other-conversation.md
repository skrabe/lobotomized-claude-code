<!--
name: 'Tool Result: TaskStop name belongs to another conversation'
description: >-
  Tells Claude a task was not stopped because the name belongs to an agent from
  another conversation
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_TASKSTOP_NAME_OTHER_CONVERSATION_VAR_0
-->
Not stopped. That name belongs to ${TOOL_RESULT_TASKSTOP_NAME_OTHER_CONVERSATION_VAR_0.id}, an agent from another conversation. Use the ID of the agent you mean.
