<!--
name: 'Steward watch blocked: plugin shell hook'
description: >-
  Reason a watch cannot start: a plugin, possibly set up by the organization,
  has a hook that checks shell commands, and the steward’s own git and gh would
  skip it.
ccVersion: 2.1.336
variables:
  - DATA_STEWARD_WATCH_BLOCKED_PLUGIN_SHELL_HOOK_VAR_0
  - DATA_STEWARD_WATCH_BLOCKED_PLUGIN_SHELL_HOOK_VAR_1
  - DATA_STEWARD_WATCH_BLOCKED_PLUGIN_SHELL_HOOK_VAR_2
-->
${DATA_STEWARD_WATCH_BLOCKED_PLUGIN_SHELL_HOOK_VAR_0.test(DATA_STEWARD_WATCH_BLOCKED_PLUGIN_SHELL_HOOK_VAR_1.plugin??"")?`the plugin ${DATA_STEWARD_WATCH_BLOCKED_PLUGIN_SHELL_HOOK_VAR_1.plugin}, which your organization may have set up,`:"a plugin that your organization may have set up"} has a hook that checks shell commands, and ${DATA_STEWARD_WATCH_BLOCKED_PLUGIN_SHELL_HOOK_VAR_2}'s own git and gh would skip it
