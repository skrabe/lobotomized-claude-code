<!--
name: 'Slash Command: Steward git branch name unhandled'
description: >-
  Reason /steward won't start: the current branch's name can't be handled, with
  steps to rename and push it
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_STEWARD_GIT_BRANCH_NAME_UNHANDLED_VAR_0
-->
this branch has a name that a watch can't handle. ${SLASH_COMMAND_STEWARD_GIT_BRANCH_NAME_UNHANDLED_VAR_0}. Rename it (git branch -m NEW-NAME), push it (git push -u origin NEW-NAME), open a new request from it if the old name had one, then run the command again
