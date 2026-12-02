<!--
name: 'Slash Command: Steward git no remote'
description: >-
  Reason /steward won't start: the checkout has no remote, with commands to add
  one and push
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_STEWARD_GIT_NO_REMOTE_VAR_0
-->
this checkout has no remote. Add one with git remote add origin ADDRESS, commit your work, run git push -u origin HEAD, then ${SLASH_COMMAND_STEWARD_GIT_NO_REMOTE_VAR_0}
