<!--
name: 'Tool Result: SendMessage hop-loop limit'
description: >-
  Not sent because too many messages bounced between two agents; tells the agent
  to report and stop
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_SEND_MESSAGE_HOP_LOOP_LIMIT_VAR_0
  - TOOL_RESULT_SEND_MESSAGE_HOP_LOOP_LIMIT_VAR_1
-->
Not sent. Too many messages have gone between you and ${TOOL_RESULT_SEND_MESSAGE_HOP_LOOP_LIMIT_VAR_0.agentName} without anyone else messaging either of you. Tell "${TOOL_RESULT_SEND_MESSAGE_HOP_LOOP_LIMIT_VAR_1}" that this limit was reached and what is left, then stop.
