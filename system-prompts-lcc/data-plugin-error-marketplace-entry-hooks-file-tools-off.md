<!--
name: 'Data: Plugin error — marketplace-entry hooks file, pre-approved tools off'
description: >-
  hook-load-failed reason when a marketplace entry names a hooks file that never
  loads or cannot be read; used inside the managed-plugin hooks cause reported
  by /model.
ccVersion: 2.1.334
variables:
  - DATA_PLUGIN_ERROR_MARKETPLACE_ENTRY_HOOKS_FILE_TOOLS_OFF_VAR_0
  - DATA_PLUGIN_ERROR_MARKETPLACE_ENTRY_HOOKS_FILE_TOOLS_OFF_VAR_1
  - DATA_PLUGIN_ERROR_MARKETPLACE_ENTRY_HOOKS_FILE_TOOLS_OFF_VAR_2
-->
This plugin loaded, but its pre-approved tools are off: its marketplace entry names a hooks file that ${DATA_PLUGIN_ERROR_MARKETPLACE_ENTRY_HOOKS_FILE_TOOLS_OFF_VAR_0?`never loads and can block tool use. Its author must move those hooks to hooks/hooks.json or plugin.json and remove the file from the entry: ${DATA_PLUGIN_ERROR_MARKETPLACE_ENTRY_HOOKS_FILE_TOOLS_OFF_VAR_1}`:`cannot be read. Run /reload-plugins. If this stays, its author must fix the file or remove it from the entry: ${DATA_PLUGIN_ERROR_MARKETPLACE_ENTRY_HOOKS_FILE_TOOLS_OFF_VAR_1} (${DATA_PLUGIN_ERROR_MARKETPLACE_ENTRY_HOOKS_FILE_TOOLS_OFF_VAR_2})`}
