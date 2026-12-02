<!--
name: 'System Reminder: Steward merge changes Claude Code load folder'
description: >-
  Leaves a merge to the user when it would change a file in a folder Claude Code
  may load from
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_STEWARD_MERGE_CHANGES_CLAUDE_CODE_LOAD_FOLDER_VAR_0
-->
this merge would change a file in a folder that Claude Code may load from, which can be this whole checkout. What stands there can run at the next start, so this merge is the user's. Tell them once to read what it brings first (git diff HEAD...${SYSTEM_REMINDER_STEWARD_MERGE_CHANGES_CLAUDE_CODE_LOAD_FOLDER_VAR_0}), that they can then merge ${SYSTEM_REMINDER_STEWARD_MERGE_CHANGES_CLAUDE_CODE_LOAD_FOLDER_VAR_0} in this checkout and push it themselves, and that if their merge ends this watch, they run /steward again. Don't try it again until they have merged it
