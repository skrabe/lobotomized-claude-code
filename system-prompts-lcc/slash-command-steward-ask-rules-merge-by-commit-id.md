<!--
name: 'Slash Command: Steward ask rules miss commit-id merge'
description: >-
  Warns that the watch merges by commit id, which branch-named ask rules don't
  match, and how to add a matching ask rule
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_STEWARD_ASK_RULES_MERGE_BY_COMMIT_ID_VAR_0
  - SLASH_COMMAND_STEWARD_ASK_RULES_MERGE_BY_COMMIT_ID_VAR_1
  - SLASH_COMMAND_STEWARD_ASK_RULES_MERGE_BY_COMMIT_ID_VAR_2
  - SLASH_COMMAND_STEWARD_ASK_RULES_MERGE_BY_COMMIT_ID_VAR_3
  - SLASH_COMMAND_STEWARD_ASK_RULES_MERGE_BY_COMMIT_ID_VAR_4
-->
${SLASH_COMMAND_STEWARD_ASK_RULES_MERGE_BY_COMMIT_ID_VAR_0?`${SLASH_COMMAND_STEWARD_ASK_RULES_MERGE_BY_COMMIT_ID_VAR_1} The exception is ${SLASH_COMMAND_STEWARD_ASK_RULES_MERGE_BY_COMMIT_ID_VAR_2}, which ${SLASH_COMMAND_STEWARD_ASK_RULES_MERGE_BY_COMMIT_ID_VAR_3} to you`:`Whatever the other lines say, ${SLASH_COMMAND_STEWARD_ASK_RULES_MERGE_BY_COMMIT_ID_VAR_3} ${SLASH_COMMAND_STEWARD_ASK_RULES_MERGE_BY_COMMIT_ID_VAR_2} to you`}: the watch merges by commit id, which a rule that names the branch doesn't match. To be asked instead, add the ask rule ${SLASH_COMMAND_STEWARD_ASK_RULES_MERGE_BY_COMMIT_ID_VAR_4}(git * merge *) to your user settings in /permissions, then run /steward again.
