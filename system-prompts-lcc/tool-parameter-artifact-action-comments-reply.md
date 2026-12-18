<!--
name: Artifact Action Parameter — Comments And Reply
description: >-
  Clause appended to the Artifact tool's `action` enum .describe() text
  explaining the 'comments' and 'reply' actions; ships in the tool's input
  schema to the model.
ccVersion: 2.1.352
variables:
  - ARTIFACT_RESOLVE_WHEN_GUIDANCE
-->
activation can later be gone (Claude's access revoked, or the thread deleted) but survives a republish or rename, and is unrelated to whether a thread is resolved (resolved threads still accept replies). 'resolve' marks one comment thread resolved (pass `url`, `thread_id`) — use it when the user asks, and by yourself ${ARTIFACT_RESOLVE_WHEN_GUIDANCE} Resolve a thread you did not act on only when the user asked you to close it, never to tidy away feedback; a brief reply saying what you did before resolving helps the commenter see what happened. A thread already marked resolved stays resolved — answer new comments there with a reply, never by re-resolving.
