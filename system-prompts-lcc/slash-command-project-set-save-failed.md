<!--
name: 'Slash Command: /project — Set, Save Failed'
description: >-
  /project --save output when the Project applies until restart but could not be
  saved to the settings file, so new sessions in the folder won't use it.
ccVersion: 2.1.336
variables:
  - SLASH_COMMAND_PROJECT_SET_SAVE_FAILED_VAR_0
  - SLASH_COMMAND_PROJECT_SET_SAVE_FAILED_VAR_1
  - SLASH_COMMAND_PROJECT_SET_SAVE_FAILED_VAR_2
-->
${SLASH_COMMAND_PROJECT_SET_SAVE_FAILED_VAR_0}, until Claude Code restarts. ${SLASH_COMMAND_PROJECT_SET_SAVE_FAILED_VAR_1} Couldn't save it in ${SLASH_COMMAND_PROJECT_SET_SAVE_FAILED_VAR_2}, so new sessions in this folder won't use it. Check that it holds valid JSON and that you can write to it, then try again.
