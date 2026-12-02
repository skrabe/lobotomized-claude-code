<!--
name: 'Slash Command: Artifact type no brief'
description: >-
  Tells Claude no brief was given, to ask the user once before creating
  anything, then decide and state assumptions
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_ARTIFACT_TYPE_NO_BRIEF_VAR_0
-->
No brief was given — ask the user ${SLASH_COMMAND_ARTIFACT_TYPE_NO_BRIEF_VAR_0} before creating anything. Ask once, with one card, one form or one plain message. Once that has been answered, skipped or timed out, treat any questions the type's instructions ask about what to make as settled: decide, use clearly marked placeholders if there is still no subject, and say what you assumed.
