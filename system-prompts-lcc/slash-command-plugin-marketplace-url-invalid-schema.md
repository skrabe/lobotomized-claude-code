<!--
name: 'Slash Command: Plugin Marketplace URL Invalid Schema'
description: >-
  Error when a marketplace downloaded from a URL fails schema validation,
  listing each failing path and message.
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_PLUGIN_MARKETPLACE_URL_INVALID_SCHEMA_VAR_0
  - SLASH_COMMAND_PLUGIN_MARKETPLACE_URL_INVALID_SCHEMA_VAR_1
-->
Invalid marketplace schema from URL: ${SLASH_COMMAND_PLUGIN_MARKETPLACE_URL_INVALID_SCHEMA_VAR_0.error.issues.map((SLASH_COMMAND_PLUGIN_MARKETPLACE_URL_INVALID_SCHEMA_VAR_1)=>`${SLASH_COMMAND_PLUGIN_MARKETPLACE_URL_INVALID_SCHEMA_VAR_1.path.join(".")}: ${SLASH_COMMAND_PLUGIN_MARKETPLACE_URL_INVALID_SCHEMA_VAR_1.message}`).join(", ")}
