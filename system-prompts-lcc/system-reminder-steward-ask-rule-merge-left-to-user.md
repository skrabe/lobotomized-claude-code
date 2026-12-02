<!--
name: 'System Reminder: Steward ask rule merge left to user'
description: >-
  Leaves a merge to the user because ask rules can't match a commit-id merge,
  with two ways forward
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_STEWARD_ASK_RULE_MERGE_LEFT_TO_USER_VAR_0
  - SYSTEM_REMINDER_STEWARD_ASK_RULE_MERGE_LEFT_TO_USER_VAR_1
-->
this session's rules ask before a merge of ${SYSTEM_REMINDER_STEWARD_ASK_RULE_MERGE_LEFT_TO_USER_VAR_0}, or couldn't be read, and a watch's merge names a commit, which such a rule doesn't match, so nothing would ask, and this merge is the user's. Tell them once that they have two ways. They can merge ${SYSTEM_REMINDER_STEWARD_ASK_RULE_MERGE_LEFT_TO_USER_VAR_0} in this checkout and push it themselves: if that ends this watch, they run /steward again. Or, outside don't ask mode, they can add the ask rule ${SYSTEM_REMINDER_STEWARD_ASK_RULE_MERGE_LEFT_TO_USER_VAR_1}(git * merge *) to their user settings in /permissions and run /steward again, so that the watch's merge asks too (a change to this project's settings would end the watch). Don't try it again in this pass, nor later until they have done one of these
