<!--
name: 'Slash Command: Steward Bash withheld by MXC backend'
description: >-
  Reason the watch can't run: the sandbox's MXC backend runs PowerShell only,
  with the settings change that fixes it
ccVersion: 2.1.340
-->
a watch runs its commands in the Bash tool, which this session doesn't have: the sandbox's MXC backend runs PowerShell commands only. To watch, whoever manages the sandbox settings can set sandbox.windows.backend to "sandboxuser" and run claude sandbox install. That backend needs Git for Windows. Then quit Claude Code and start it again
