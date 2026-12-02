<!--
name: 'Slash command: plugin validate session.append foreign row'
description: >-
  Plugin validate warning that $.session.append names a row not under this
  plugin's name.
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_PLUGIN_VALIDATE_SESSION_APPEND_ROW_FOREIGN_NAME_VAR_0
  - SLASH_COMMAND_PLUGIN_VALIDATE_SESSION_APPEND_ROW_FOREIGN_NAME_VAR_1
-->
$.session.append names a row ${SLASH_COMMAND_PLUGIN_VALIDATE_SESSION_APPEND_ROW_FOREIGN_NAME_VAR_0(SLASH_COMMAND_PLUGIN_VALIDATE_SESSION_APPEND_ROW_FOREIGN_NAME_VAR_1,200)}, which is not under this plugin's name
