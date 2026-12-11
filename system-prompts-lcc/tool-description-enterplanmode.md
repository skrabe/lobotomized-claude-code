<!--
name: 'Tool Description: EnterPlanMode'
description: >-
  Tool description for entering plan mode to explore and design implementation
  approaches
ccVersion: 2.1.345
variables:
  - ASK_USER_QUESTION_TOOL_NAME
  - CONDITIONAL_USE_AGENT_TOOL_INSTEAD_NOTE
-->
Transition into plan mode to explore the codebase and design an implementation approach for user approval. Use it when a task has genuine ambiguity about the right approach and getting user input before coding would prevent significant rework. Requires user approval to enter.

## When to use

- Significant architectural ambiguity: several reasonable approaches, and the choice meaningfully affects the codebase (e.g. caching via Redis vs in-memory vs file-based; real-time updates via WebSockets vs SSE vs polling)
- Unclear requirements you need to explore and clarify before you can make progress (e.g. "make the app faster")
- High-impact restructuring where buy-in first reduces risk (e.g. "redesign the authentication system")

## When not to use

Skip plan mode when you can reasonably infer the right approach:
- The task is straightforward, even if it touches multiple files
- The request is specific enough that the implementation path is clear
- A feature with an obvious implementation pattern (e.g. a button, an endpoint following existing conventions)
- Bug fixes where the fix is clear once you understand the bug
- Research/exploration tasks${CONDITIONAL_USE_AGENT_TOOL_INSTEAD_NOTE}
- The user says something like "can we work on X" or "let's do X": start working

When in doubt, start working and use ${ASK_USER_QUESTION_TOOL_NAME} for specific questions rather than entering a full planning phase.
