<!--
name: 'Plugin command source: leads into untrusted launch folder'
description: >-
  Refusal when a plugin's command now leads into this session's project folder,
  which has no saved trust record; nothing was updated
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_PLUGIN_COMMAND_SOURCE_UNTRUSTED_LAUNCH_FOLDER_VAR_0
  - SLASH_COMMAND_PLUGIN_COMMAND_SOURCE_UNTRUSTED_LAUNCH_FOLDER_VAR_1
  - SLASH_COMMAND_PLUGIN_COMMAND_SOURCE_UNTRUSTED_LAUNCH_FOLDER_VAR_2
-->
${SLASH_COMMAND_PLUGIN_COMMAND_SOURCE_UNTRUSTED_LAUNCH_FOLDER_VAR_0(SLASH_COMMAND_PLUGIN_COMMAND_SOURCE_UNTRUSTED_LAUNCH_FOLDER_VAR_1.pluginId,200)}'s command now leads to \`${SLASH_COMMAND_PLUGIN_COMMAND_SOURCE_UNTRUSTED_LAUNCH_FOLDER_VAR_0(SLASH_COMMAND_PLUGIN_COMMAND_SOURCE_UNTRUSTED_LAUNCH_FOLDER_VAR_2,300)}\`, inside this session's project, which has no saved trust record. Nothing was updated. If you trust that folder as the plugin's source, uninstall the plugin and install it again from this session's folder.
