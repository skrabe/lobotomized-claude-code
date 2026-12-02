<!--
name: 'MCP server error: plugin packages unsafe'
description: >-
  Failed-server error when a plugin's packages can't be installed safely, with
  the failed check
ccVersion: 2.1.334
variables:
  - MCP_SERVER_ERROR_PLUGIN_PACKAGES_UNSAFE_VAR_0
  - MCP_SERVER_ERROR_PLUGIN_PACKAGES_UNSAFE_VAR_1
-->
Not started: this plugin's packages can't be installed safely: ${MCP_SERVER_ERROR_PLUGIN_PACKAGES_UNSAFE_VAR_0.get(MCP_SERVER_ERROR_PLUGIN_PACKAGES_UNSAFE_VAR_1)??"they failed a check"}. Update the plugin once its author has fixed it.
