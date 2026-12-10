<!--
name: 'Tool Description: mark chapter tool'
description: >-
  Tool description instructing the model to mark a new session chapter on
  meaningful phase shifts using a short noun-phrase title.
ccVersion: 2.1.340
-->
Mark the start of a new chapter in this session.

Call this when the work shifts to a meaningfully different phase — e.g. after finishing exploration and starting implementation, after a fix lands and you move to verification, or when the user pivots to an unrelated request. The user sees a divider in the transcript and a floating table of contents for jumping between chapters.

Use sparingly: a chapter should cover a coherent stretch of work, not every tool call. A typical session has 3–8 chapters. Do not mark a chapter for the very first message — the session start is implicit.

The title is a short noun phrase ("Codebase exploration", "Auth bug fix", "Test verification"), not a sentence.
