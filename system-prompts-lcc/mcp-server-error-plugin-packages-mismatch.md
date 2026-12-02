<!--
name: 'MCP server error: plugin packages missing or mismatched'
description: >-
  Failed-server error when a plugin's installed packages are missing, don't
  match its lockfile, or have no Node.js entry
ccVersion: 2.1.334
variables:
  - MCP_SERVER_ERROR_PLUGIN_PACKAGES_MISMATCH_VAR_0
  - MCP_SERVER_ERROR_PLUGIN_PACKAGES_MISMATCH_VAR_1
-->
Not started: this plugin's installed packages are missing, don't match its lockfile, or hold no program that Node.js can start. To fix it, ${MCP_SERVER_ERROR_PLUGIN_PACKAGES_MISMATCH_VAR_0==="not_installed"?`${MCP_SERVER_ERROR_PLUGIN_PACKAGES_MISMATCH_VAR_1}, or `:""}uninstall the plugin and install it again. The server is tried again within 15 minutes.
