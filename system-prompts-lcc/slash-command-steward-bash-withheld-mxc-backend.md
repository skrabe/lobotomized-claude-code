<!--
name: 'Slash Command: Steward Bash withheld by MXC backend'
description: >-
  Reason the watch can't run: the sandbox's MXC backend runs PowerShell only,
  with the settings change that fixes it
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_STEWARD_BASH_WITHHELD_MXC_BACKEND_VAR_0
-->
${SLASH_COMMAND_STEWARD_BASH_WITHHELD_MXC_BACKEND_VAR_0}: the sandbox's MXC backend runs PowerShell commands only. To watch, whoever manages the sandbox settings can set sandbox.windows.backend to "sandboxuser" and run claude sandbox install. That backend needs Git for Windows. Then quit Claude Code and start it again
