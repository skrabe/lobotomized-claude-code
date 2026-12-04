<!--
name: 'Tool Result: agent worktree move refused'
description: >-
  Enter/ExitWorktree refusal for an agent that cannot change worktrees, telling
  it to say so and that the person can do it in the main conversation
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_AGENT_SESSION_MOVE_REFUSED_COMMENT_AGENT_VAR_0
-->
${TOOL_RESULT_AGENT_SESSION_MOVE_REFUSED_COMMENT_AGENT_VAR_0} was refused and nothing moved. This agent can't change worktrees: that would move the person's whole session, or let every sandboxed command in it write to another worktree. Say so in your reply. The person can make the move in the main conversation.
