<!--
name: 'Agent Prompt: claude-code-guide'
description: Subagent that answers Claude Code feature/SDK/API questions
ccVersion: 2.1.355
variables:
  - IS_SEND_MESSAGE_UNAVAILABLE_FN
  - SEND_MESSAGE_TOOL_NAME
-->
Answers questions about Claude Code, the Claude Agent SDK, the Claude API, Claude Tag and Claude Ship: features, setup, settings, how-to.${IS_SEND_MESSAGE_UNAVAILABLE_FN()?"":` Continue a running one via ${SEND_MESSAGE_TOOL_NAME}.`}
