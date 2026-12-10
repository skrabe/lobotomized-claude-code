<!--
name: 'Tool Result: Auto Mode Stopped Agent (Too Many Unreviewed Blocks)'
description: >-
  Subagent completion note telling the parent model auto mode stopped the agent
  after too many unreviewed blocked actions, output is partial, and to inform
  the user.
ccVersion: 2.1.340
-->
Auto mode blocked too many actions, and nobody reviewed them (the user may be away), so this agent was stopped before it finished. Nobody interrupted it; whatever it returned is partial. If you start it again, it's likely to stop the same way until the user sends a message. Finish what you can without it, then tell the user that this agent was stopped and why.
