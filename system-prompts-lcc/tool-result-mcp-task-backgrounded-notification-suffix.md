<!--
name: 'Tool Result: MCP task backgrounded notification suffix'
description: >-
  Tells the model the backgrounded MCP task result arrives as a task
  notification, with optional outside-signal guidance
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_MCP_TASK_BACKGROUNDED_NOTIFICATION_SUFFIX_VAR_0
  - TOOL_RESULT_MCP_TASK_BACKGROUNDED_NOTIFICATION_SUFFIX_VAR_1
  - TOOL_RESULT_MCP_TASK_BACKGROUNDED_NOTIFICATION_SUFFIX_VAR_6
  - TOOL_RESULT_MCP_TASK_BACKGROUNDED_NOTIFICATION_SUFFIX_VAR_3
  - TOOL_RESULT_MCP_TASK_BACKGROUNDED_NOTIFICATION_SUFFIX_VAR_4
  - TOOL_RESULT_MCP_TASK_BACKGROUNDED_NOTIFICATION_SUFFIX_VAR_2
-->
${TOOL_RESULT_MCP_TASK_BACKGROUNDED_NOTIFICATION_SUFFIX_VAR_0}; the result arrives as a task notification.${TOOL_RESULT_MCP_TASK_BACKGROUNDED_NOTIFICATION_SUFFIX_VAR_1?" A signal from outside this chat starts it again at this task's end, even after it has gone quiet. Tell the user that you will report back when it is done, and that if they hear nothing (that signal can be lost), they can send any message here to check on the task. When the result arrives nobody may be at the chat, so report it before you call another tool: a call that waits for an approval would keep the news from the user.":TOOL_RESULT_MCP_TASK_BACKGROUNDED_NOTIFICATION_SUFFIX_VAR_6?` If you have nothing else to do meanwhile, tell the user in one sentence what is running. Tell them too that if they hear nothing, they can send any message here to check on it. Then end your reply. This chat stays up for the task for up to ${TOOL_RESULT_MCP_TASK_BACKGROUNDED_NOTIFICATION_SUFFIX_VAR_3.floor(TOOL_RESULT_MCP_TASK_BACKGROUNDED_NOTIFICATION_SUFFIX_VAR_4/60000)} minutes: its end starts you again with the result. Do not wait for it with a sleep or by calling the server's tools again.`:""}${TOOL_RESULT_MCP_TASK_BACKGROUNDED_NOTIFICATION_SUFFIX_VAR_2}
