<!--
name: 'Slash Command: Steward merge names commit rule'
description: Rule that a merge must name the commit Claude Code looked at
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_STEWARD_MERGE_NAMES_COMMIT_RULE_VAR_0
  - SLASH_COMMAND_STEWARD_MERGE_NAMES_COMMIT_RULE_VAR_1
  - SLASH_COMMAND_STEWARD_MERGE_NAMES_COMMIT_RULE_VAR_2
  - SLASH_COMMAND_STEWARD_MERGE_NAMES_COMMIT_RULE_VAR_3
-->
- A merge that names a branch, or any commit but the one that \`${SLASH_COMMAND_STEWARD_MERGE_NAMES_COMMIT_RULE_VAR_0}/${SLASH_COMMAND_STEWARD_MERGE_NAMES_COMMIT_RULE_VAR_1}\` or \`${SLASH_COMMAND_STEWARD_MERGE_NAMES_COMMIT_RULE_VAR_2}/${SLASH_COMMAND_STEWARD_MERGE_NAMES_COMMIT_RULE_VAR_3}\` holds now. The lines written out ahead of a merge print that commit's id: put it in the merge in place of SHA. A fetch can move a branch while a merge waits for an answer, so the merge has to name the commit that Claude Code looked at.
