<!--
name: 'Tool Result: Agent name belongs to another conversation (with ID)'
description: >-
  Tells Claude a name points at an agent from another conversation, giving that
  agent's ID to use only if meant
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_AGENT_NAME_OTHER_CONVERSATION_WITH_ID_VAR_0
-->
That name belongs to ${TOOL_RESULT_AGENT_NAME_OTHER_CONVERSATION_WITH_ID_VAR_0}, an agent from another conversation (/clear or /resume). For an agent you started here, use the ID from its launch result. Use ${TOOL_RESULT_AGENT_NAME_OTHER_CONVERSATION_WITH_ID_VAR_0} only if you mean the other conversation's agent.
