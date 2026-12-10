<!--
name: 'Tool Result: Agent name is reserved'
description: >-
  Validation error returned when a spawned agent is given a reserved name (main,
  team-lead, user, system) or an agent-id-shaped name.
ccVersion: 2.1.340
-->
name must not be a reserved name ("main", "team-lead", "user" or "system", in any spelling) or have the shape of an agent id or a session id — those already address a recipient directly
