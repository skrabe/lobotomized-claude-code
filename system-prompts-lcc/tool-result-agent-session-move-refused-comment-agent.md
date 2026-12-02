<!--
name: 'Tool Result: Session move refused for comment or Slack agent'
description: >-
  Tells Claude a worktree call was refused because the agent works from a
  comment or Slack thread and should say so in its reply
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_AGENT_SESSION_MOVE_REFUSED_COMMENT_AGENT_VAR_0
-->
${TOOL_RESULT_AGENT_SESSION_MOVE_REFUSED_COMMENT_AGENT_VAR_0} was refused and nothing moved. This agent is working from a comment or a Slack thread, and the call would move the person's whole session. Say so in your reply. The person can ask for it in the main conversation.
