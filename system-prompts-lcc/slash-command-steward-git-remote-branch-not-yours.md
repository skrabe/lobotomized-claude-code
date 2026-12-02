<!--
name: 'Slash Command: Steward git remote branch not yours'
description: >-
  Reason /steward won't start: a same-named remote branch can't be shown to be
  the user's, with how to track or rename
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_STEWARD_GIT_REMOTE_BRANCH_NOT_YOURS_VAR_0
  - SLASH_COMMAND_STEWARD_GIT_REMOTE_BRANCH_NOT_YOURS_VAR_1
  - SLASH_COMMAND_STEWARD_GIT_REMOTE_BRANCH_NOT_YOURS_VAR_2
-->
${SLASH_COMMAND_STEWARD_GIT_REMOTE_BRANCH_NOT_YOURS_VAR_0} has a branch named ${SLASH_COMMAND_STEWARD_GIT_REMOTE_BRANCH_NOT_YOURS_VAR_1}, but I can't tell that it's yours: your branch doesn't track it, and nothing shows that its last commit was pushed from this checkout. If it's yours, run git branch -u ${SLASH_COMMAND_STEWARD_GIT_REMOTE_BRANCH_NOT_YOURS_VAR_0}/${SLASH_COMMAND_STEWARD_GIT_REMOTE_BRANCH_NOT_YOURS_VAR_1}. If it isn't, run git branch -m NEW-NAME, then git push -u ${SLASH_COMMAND_STEWARD_GIT_REMOTE_BRANCH_NOT_YOURS_VAR_0} HEAD. Then ${SLASH_COMMAND_STEWARD_GIT_REMOTE_BRANCH_NOT_YOURS_VAR_2}
