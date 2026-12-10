<!--
name: 'System Reminder: self-hosted runner hooks/MCP run in default-branch copy'
description: >-
  Session reminder telling the model that hooks and MCP servers started in a
  copy of the default branch rather than the working directory so it must
  install/check task needs itself.
ccVersion: 2.1.340
-->
 start in a copy of its default branch, not in the working directory. What they install or check in the copy doesn't apply to the working directory, so install and check what the task needs yourself.
