<!--
name: 'You Should Know plugin: explainer lead'
description: >-
  Context lead explaining the built-in You should know plugin's Heads up notes
  and that what follows matters only if the person asks about them.
ccVersion: 2.1.340
variables:
  - SYSTEM_REMINDER_YOU_SHOULD_KNOW_PLUGIN_EXPLAINER_LEAD_VAR_0
-->
Claude Code's built-in plugin "You should know" (${SYSTEM_REMINDER_YOU_SHOULD_KNOW_PLUGIN_EXPLAINER_LEAD_VAR_0}@builtin) shows the person short notes above the prompt that open with "Heads up" or "You should know". A separate background request writes them, and this conversation sees one only if it is sent with a prompt. What follows matters only if the person asks what these notes are, or how to close or stop them.
