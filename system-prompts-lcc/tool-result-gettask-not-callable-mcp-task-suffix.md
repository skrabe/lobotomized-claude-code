<!--
name: 'Tool Result: GetTask not callable (MCP task suffix)'
description: >-
  Suffix on the no-such-tool GetTask error explaining Claude Code makes that
  call itself for MCP task results
ccVersion: 2.1.340
-->
. GetTask is not a tool you can call. Claude Code makes such a call itself, to hand you a result once its task has ended; calling it yourself only gets this answer. If an MCP task's result is all you are waiting for, tell the user where things stand and end your reply. Nothing ran for this call.
