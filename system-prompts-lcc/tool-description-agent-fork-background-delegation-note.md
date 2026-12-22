<!--
name: 'Tool Description: Agent (fork runs in background)'
description: >-
  Agent tool description fragment explaining that a fork runs in the background,
  keeps its tool output out of the parent's context, and that the fork itself
  must execute directly rather than re-delegate.
ccVersion: 2.1.355
variables:
  - TOOL_DESCRIPTION_AGENT_FORK_BACKGROUND_DELEGATION_NOTE_VAR_0
-->



A fork keeps its tool output out of your context. If you are the fork, do the work yourself. Agents run in the background and you are notified when one finishes.${TOOL_DESCRIPTION_AGENT_FORK_BACKGROUND_DELEGATION_NOTE_VAR_0} Until then, report its result as pending.
