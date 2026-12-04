<!--
name: 'System Reminder: agent skills outside plugin not preloaded'
description: >-
  Tells a plugin agent which skills from outside its plugin were not preloaded
  and to tell the requester they are missing
ccVersion: 2.1.336
variables:
  - SYSTEM_REMINDER_AGENT_SKILLS_OUTSIDE_PLUGIN_NOT_PRELOADED_VAR_0
-->
These skills from outside your plugin were not preloaded: ${SYSTEM_REMINDER_AGENT_SKILLS_OUTSIDE_PLUGIN_NOT_PRELOADED_VAR_0.join(", ")}. A permission rule or setting keeps them from this agent, a rule asks first and nobody can answer as an agent starts, or the file is not read yet. Tell the person who asked that they are missing.
