<!--
name: 'Plugin command source: printed path may change per process'
description: >-
  Refusal when a plugin source command prints a path through /proc or /dev/fd
  (or too long to follow), so nothing was installed or updated
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_PLUGIN_COMMAND_SOURCE_PATH_MAY_CHANGE_PER_PROCESS_VAR_0
  - SLASH_COMMAND_PLUGIN_COMMAND_SOURCE_PATH_MAY_CHANGE_PER_PROCESS_VAR_1
  - SLASH_COMMAND_PLUGIN_COMMAND_SOURCE_PATH_MAY_CHANGE_PER_PROCESS_VAR_2
-->
Plugin source command \`${SLASH_COMMAND_PLUGIN_COMMAND_SOURCE_PATH_MAY_CHANGE_PER_PROCESS_VAR_0}\` printed \`${SLASH_COMMAND_PLUGIN_COMMAND_SOURCE_PATH_MAY_CHANGE_PER_PROCESS_VAR_1(SLASH_COMMAND_PLUGIN_COMMAND_SOURCE_PATH_MAY_CHANGE_PER_PROCESS_VAR_2,200)}\`, which goes through /proc or /dev/fd, directly or by a link, or is too long to follow, so it may lead to a different folder in each session. Nothing was installed or updated. Ask the plugin's author to print the plugin folder's real path.
