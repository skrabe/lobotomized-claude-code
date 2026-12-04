<!--
name: 'Data: idleCompaction setting description'
description: >-
  Description of the `idleCompaction` setting in Claude Code's settings JSON
  schema. The model reads it through /update-config and settings validation
  errors; it is also shown to users in the settings help.
ccVersion: 2.1.336
-->
Set to false to stop Claude Code from compacting a long conversation while the session is idle, or before your first message when you resume one whose prompt cache has expired. Defaults to true.
