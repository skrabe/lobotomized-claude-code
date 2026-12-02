<!--
name: 'Skill: Design sync tell-user preamble'
description: >-
  Tells Claude to first relay a fixed message to the user and briefly explain
  why this session can't publish, then carry on
ccVersion: 2.1.334
variables:
  - SKILL_DESIGN_SYNC_TELL_USER_PREAMBLE_VAR_0
  - SKILL_DESIGN_SYNC_TELL_USER_PREAMBLE_VAR_1
  - SKILL_DESIGN_SYNC_TELL_USER_PREAMBLE_VAR_2
-->
Before anything else, tell the user this, as written: "${SKILL_DESIGN_SYNC_TELL_USER_PREAMBLE_VAR_0} ${SKILL_DESIGN_SYNC_TELL_USER_PREAMBLE_VAR_1}" Then tell them briefly why this session can't publish, from what follows. Any step it names is for a later run, and this run goes on. ${SKILL_DESIGN_SYNC_TELL_USER_PREAMBLE_VAR_2.whyNoArtifact} Now carry on with the text below.
