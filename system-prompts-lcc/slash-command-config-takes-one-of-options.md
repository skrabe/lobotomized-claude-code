<!--
name: 'Slash command: config value takes one of options'
description: >-
  Refusal that a setting value must be one of the listed options, returned when
  a plugin hook rewrites a picked value to one not in the options.
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_CONFIG_TAKES_ONE_OF_OPTIONS_VAR_0
  - SLASH_COMMAND_CONFIG_TAKES_ONE_OF_OPTIONS_VAR_1
-->
${SLASH_COMMAND_CONFIG_TAKES_ONE_OF_OPTIONS_VAR_0} takes one of: ${SLASH_COMMAND_CONFIG_TAKES_ONE_OF_OPTIONS_VAR_1.options.join(", ")}.
