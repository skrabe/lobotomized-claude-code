<!--
name: 'Slash Command: Plugin Marketplace Config File Corrupted'
description: >-
  Error when the stored marketplace configuration file fails schema validation,
  listing each failing path and message.
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_PLUGIN_MARKETPLACE_CONFIG_FILE_CORRUPTED_VAR_0
  - SLASH_COMMAND_PLUGIN_MARKETPLACE_CONFIG_FILE_CORRUPTED_VAR_1
-->
Marketplace configuration file is corrupted: ${SLASH_COMMAND_PLUGIN_MARKETPLACE_CONFIG_FILE_CORRUPTED_VAR_0.error.issues.map((SLASH_COMMAND_PLUGIN_MARKETPLACE_CONFIG_FILE_CORRUPTED_VAR_1)=>`${SLASH_COMMAND_PLUGIN_MARKETPLACE_CONFIG_FILE_CORRUPTED_VAR_1.path.join(".")}: ${SLASH_COMMAND_PLUGIN_MARKETPLACE_CONFIG_FILE_CORRUPTED_VAR_1.message}`).join(", ")}
