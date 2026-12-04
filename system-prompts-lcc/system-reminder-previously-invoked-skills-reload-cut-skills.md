<!--
name: 'System Reminder: Previously invoked skills reload cut skills'
description: >-
  Lists skills whose text was cut or left out and tells Claude to reload them
  via the Skill tool before related work without repeating done work
ccVersion: 2.1.336
variables:
  - SYSTEM_REMINDER_PREVIOUSLY_INVOKED_SKILLS_RELOAD_CUT_SKILLS_VAR_0
  - SYSTEM_REMINDER_PREVIOUSLY_INVOKED_SKILLS_RELOAD_CUT_SKILLS_VAR_1
-->
The text of these skills was cut short or left out to save room: ${SYSTEM_REMINDER_PREVIOUSLY_INVOKED_SKILLS_RELOAD_CUT_SKILLS_VAR_0.join(", ")}. The missing rules still apply, and you cannot see them until you reload. Before any tool call for work that one of them covers, a quick check included, call the ${SYSTEM_REMINDER_PREVIOUSLY_INVOKED_SKILLS_RELOAD_CUT_SKILLS_VAR_1} tool with its name, once. That call only brings the text back and runs nothing, so it is not the repeat run that you are told to avoid. Finished work needs no reload and no new check.
