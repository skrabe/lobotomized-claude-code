<!--
name: 'Slash Command: /plugin validate state.set foreign owner default remedy'
description: >-
  Fallback remedy appended to the state.set foreign-owner finding when the owner
  offers no contract text: only the owner writes the value; hook its state.set
  and rewrite e.value.
ccVersion: 2.1.334
variables:
  - >-
    SLASH_COMMAND_PLUGIN_VALIDATE_HOOKS_MODULE_STATE_SET_FOREIGN_OWNER_DEFAULT_REMEDY_VAR_0
-->
only a value's owner writes it (to change what is written, hook ${SLASH_COMMAND_PLUGIN_VALIDATE_HOOKS_MODULE_STATE_SET_FOREIGN_OWNER_DEFAULT_REMEDY_VAR_0}'s state.set and rewrite e.value)
