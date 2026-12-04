<!--
name: 'Skill: steward watch limits until next message'
description: >-
  After a remote stop, says Claude can only talk until the user's next message
  lifts the watch's limits, or /clear
ccVersion: 2.1.336
variables:
  - SKILL_STEWARD_WATCH_LIMITS_UNTIL_NEXT_MESSAGE_VAR_0
-->
${SKILL_STEWARD_WATCH_LIMITS_UNTIL_NEXT_MESSAGE_VAR_0?"":" What the watch relies on couldn't be checked just now."} Until your next message, Claude can only talk to you here. Any message that you type, from a phone or browser or at the terminal, lifts the watch's limits for good, unless something that the watch relies on has changed by then. /clear lifts them too, and clears the conversation.
