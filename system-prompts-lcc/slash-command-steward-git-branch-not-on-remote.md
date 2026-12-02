<!--
name: 'Slash Command: Steward git branch not on remote'
description: >-
  Reason /steward won't start: the branch isn't on the remote yet, so commit and
  push it first
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_STEWARD_GIT_BRANCH_NOT_ON_REMOTE_VAR_0
  - SLASH_COMMAND_STEWARD_GIT_BRANCH_NOT_ON_REMOTE_VAR_1
  - SLASH_COMMAND_STEWARD_GIT_BRANCH_NOT_ON_REMOTE_VAR_2
-->
${SLASH_COMMAND_STEWARD_GIT_BRANCH_NOT_ON_REMOTE_VAR_0} isn't on ${SLASH_COMMAND_STEWARD_GIT_BRANCH_NOT_ON_REMOTE_VAR_1}. Commit your work, run git push -u ${SLASH_COMMAND_STEWARD_GIT_BRANCH_NOT_ON_REMOTE_VAR_1} HEAD, then ${SLASH_COMMAND_STEWARD_GIT_BRANCH_NOT_ON_REMOTE_VAR_2}
