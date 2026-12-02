<!--
name: 'System reminder: connector download refused DuckDB database'
description: >-
  Refusal reason that a connector file was not saved because it is a DuckDB
  database that could run its author's SQL.
ccVersion: 2.1.334
-->
its first bytes mark it as a DuckDB database, and opening one can run SQL that its author wrote, so Claude Code did not save it; running the tool again won't help, but the person can get it from the connector's own app or site if they trust whoever made it
