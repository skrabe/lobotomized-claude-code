<!--
name: 'Slash Command: Steward remote control can only stop watch'
description: >-
  Steward refusal over remote control: the command can only stop a watch there;
  anything else needs the computer
ccVersion: 2.1.336
variables:
  - SLASH_COMMAND_STEWARD_REMOTE_CONTROL_CLEAR_ENDS_WATCH_VAR_0
  - SLASH_COMMAND_STEWARD_REMOTE_CONTROL_CLEAR_ENDS_WATCH_VAR_1
-->
${SLASH_COMMAND_STEWARD_REMOTE_CONTROL_CLEAR_ENDS_WATCH_VAR_0.on===void 0?"Nothing started.":"The watch is still on."} Over remote control, /${SLASH_COMMAND_STEWARD_REMOTE_CONTROL_CLEAR_ENDS_WATCH_VAR_1} can only stop a watch. To do anything else with it, use the computer.
