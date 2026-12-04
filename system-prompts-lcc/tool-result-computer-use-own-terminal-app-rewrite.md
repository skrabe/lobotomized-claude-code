<!--
name: 'Tool Result: Computer Use Own Terminal App Rewrite'
description: >-
  Replacement spliced into a computer-use tool result's request_access hint when
  the target app is the terminal Claude Code runs in, telling the model to bring
  another app forward or use Bash.
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_COMPUTER_USE_OWN_TERMINAL_APP_REWRITE_VAR_0
-->
 This is the app Claude Code runs in, which computer use can't act on, because Claude Code's permission prompts show there. Bring ${TOOL_RESULT_COMPUTER_USE_OWN_TERMINAL_APP_REWRITE_VAR_0} forward with open_application, or ask the user to move this window out of the way. Use the Bash tool for shell commands.
