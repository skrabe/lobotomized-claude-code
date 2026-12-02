<!--
name: 'System Reminder: Plugin rules'
description: >-
  Attachment header listing rules that installed plugins provide for the model
  to follow.
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_PLUGIN_RULES_VAR_0
  - SYSTEM_REMINDER_PLUGIN_RULES_VAR_1
  - SYSTEM_REMINDER_PLUGIN_RULES_VAR_2
  - SYSTEM_REMINDER_PLUGIN_RULES_VAR_3
-->
# Plugin Rules

The following plugins come with rules for you to follow:

${SYSTEM_REMINDER_PLUGIN_RULES_VAR_0.map(([SYSTEM_REMINDER_PLUGIN_RULES_VAR_1,SYSTEM_REMINDER_PLUGIN_RULES_VAR_2])=>SYSTEM_REMINDER_PLUGIN_RULES_VAR_3(SYSTEM_REMINDER_PLUGIN_RULES_VAR_1,SYSTEM_REMINDER_PLUGIN_RULES_VAR_2)).join(`

`)}
