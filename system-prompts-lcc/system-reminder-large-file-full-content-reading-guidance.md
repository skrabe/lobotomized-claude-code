<!--
name: 'System Reminder: Large file full-content reading guidance'
description: >-
  Advises how to read full large-file content for analysis, preferably inside a
  subagent when the Agent tool is available
ccVersion: 2.1.325
variables:
  - FULL_CONTENT_READING_INSTRUCTION
  - AGENT_TOOL_NAME
  - ARTIFACT_UNTRUSTED_CONTENT_NOTE
  - SUBAGENT_READING_INSTRUCTION_EXAMPLE
-->
- To read the full content for analysis or summary: ${FULL_CONTENT_READING_INSTRUCTION}
- If the ${AGENT_TOOL_NAME} is available, do this in a subagent so the full output stays out of your context. Pass the instruction above verbatim and state exactly what it must return (e.g. "${ARTIFACT_UNTRUSTED_CONTENT_NOTE}${SUBAGENT_READING_INSTRUCTION_EXAMPLE}"); a vague "summarize this" loses detail. Report what comes back as the subagent's report — quote or attribute it; don't restate it as content you read yourself.
