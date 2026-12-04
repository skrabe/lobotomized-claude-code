<!--
name: 'Slash Command: /keybindings — Load Error'
description: >-
  /keybindings output when the keybindings file exists or was created but
  loading it reported an error.
ccVersion: 2.1.336
variables:
  - SLASH_COMMAND_KEYBINDINGS_LOAD_ERROR_VAR_0
  - SLASH_COMMAND_KEYBINDINGS_LOAD_ERROR_VAR_1
  - SLASH_COMMAND_KEYBINDINGS_LOAD_ERROR_VAR_2
-->
${SLASH_COMMAND_KEYBINDINGS_LOAD_ERROR_VAR_0?"Your keybindings are in":"Created"} ${SLASH_COMMAND_KEYBINDINGS_LOAD_ERROR_VAR_1}. ${SLASH_COMMAND_KEYBINDINGS_LOAD_ERROR_VAR_2.error}
