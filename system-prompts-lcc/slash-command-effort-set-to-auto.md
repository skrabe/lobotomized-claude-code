<!--
name: 'Slash Command: /effort — Set to Auto'
description: >-
  /effort result confirming the effort level was set to auto, optionally noting
  this session only and that ultracode was turned off.
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_EFFORT_SET_TO_AUTO_VAR_0
  - SLASH_COMMAND_EFFORT_SET_TO_AUTO_VAR_1
  - SLASH_COMMAND_EFFORT_SET_TO_AUTO_VAR_2
-->
Effort level set to auto${SLASH_COMMAND_EFFORT_SET_TO_AUTO_VAR_0}${SLASH_COMMAND_EFFORT_SET_TO_AUTO_VAR_1?" · Ultracode off":""}${SLASH_COMMAND_EFFORT_SET_TO_AUTO_VAR_2??""}
