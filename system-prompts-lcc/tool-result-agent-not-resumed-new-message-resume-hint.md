<!--
name: 'Tool Result: agent not resumed, resume via message hint'
description: >-
  Variant of the new-message refusal used when the session can message agents:
  tells the model to resume the agent by messaging its id rather than
  relaunching.
ccVersion: 2.1.340
variables:
  - TOOL_RESULT_AGENT_NOT_RESUMED_NEW_MESSAGE_RESUME_HINT_VAR_1
-->
A new message has come in.

You will read it next. Decide then whether this work should go on. If it should, resume this agent rather than launch it again: send a message to its agent id with the ${TOOL_RESULT_AGENT_NOT_RESUMED_NEW_MESSAGE_RESUME_HINT_VAR_1} tool.
