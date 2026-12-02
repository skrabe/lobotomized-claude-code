<!--
name: 'Slash Command: Steward oddly named branch'
description: Explains a head or base branch name a watch cannot handle and how to fix it
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_STEWARD_ODDLY_NAMED_BRANCH_VAR_0
  - SLASH_COMMAND_STEWARD_ODDLY_NAMED_BRANCH_VAR_1
-->
${SLASH_COMMAND_STEWARD_ODDLY_NAMED_BRANCH_VAR_0?"its head branch has a name":"its base branch has a name"} that a watch can't handle. ${SLASH_COMMAND_STEWARD_ODDLY_NAMED_BRANCH_VAR_1}. To have the work watched, ${SLASH_COMMAND_STEWARD_ODDLY_NAMED_BRANCH_VAR_0?"if it's yours, check out the branch, rename it (git branch -m NEW-NAME), push it (git push -u origin NEW-NAME), open a pull request from it, close this one":"point the pull request at a base branch with such a name"}, and run the command again
