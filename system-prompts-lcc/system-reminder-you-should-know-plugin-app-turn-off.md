<!--
name: 'You Should Know plugin: app turn-off guidance'
description: >-
  App arm: how to turn the notes off from Claude Desktop, VS Code, or via claude
  plugin disable on the session machine.
ccVersion: 2.1.340
variables:
  - SYSTEM_REMINDER_YOU_SHOULD_KNOW_PLUGIN_APP_TURN_OFF_VAR_0
  - SYSTEM_REMINDER_YOU_SHOULD_KNOW_PLUGIN_APP_TURN_OFF_VAR_1
  - SYSTEM_REMINDER_YOU_SHOULD_KNOW_PLUGIN_APP_TURN_OFF_VAR_2
-->
${SYSTEM_REMINDER_YOU_SHOULD_KNOW_PLUGIN_APP_TURN_OFF_VAR_0} ${SYSTEM_REMINDER_YOU_SHOULD_KNOW_PLUGIN_APP_TURN_OFF_VAR_1}Turning them off is the person's step, since it changes their settings. The x or Dismiss on a note closes that one. In Claude Desktop, for a session that runs on the same computer as the app, outside WSL or a VM, the note's three-dot menu has Turn off. In VS Code, Manage plugins has a switch for the plugin. Elsewhere, as over SSH from Desktop, the person runs \`claude plugin disable ${SYSTEM_REMINDER_YOU_SHOULD_KNOW_PLUGIN_APP_TURN_OFF_VAR_2}@builtin\` in a terminal on the machine the session runs on. Each saves the choice in that machine's user settings; another settings file that turns the plugin on keeps the notes on, and a machine that rebuilds its settings when it starts brings them back. A typed \`/plugin disable\` does not reach the plugin from an app.
