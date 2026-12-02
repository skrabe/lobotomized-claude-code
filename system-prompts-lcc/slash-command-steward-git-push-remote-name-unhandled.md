<!--
name: 'Slash Command: Steward git push remote name unhandled'
description: >-
  Reason /steward won't start: the remote the branch is pushed to has an
  unusable name, with how to rename it
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_STEWARD_GIT_PUSH_REMOTE_NAME_UNHANDLED_VAR_0
  - SLASH_COMMAND_STEWARD_GIT_PUSH_REMOTE_NAME_UNHANDLED_VAR_1
-->
the remote that ${SLASH_COMMAND_STEWARD_GIT_PUSH_REMOTE_NAME_UNHANDLED_VAR_0} is pushed to has a name that a watch can't handle. It takes letters, digits, and . _ - only. Rename it with git remote rename OLD NEW, then ${SLASH_COMMAND_STEWARD_GIT_PUSH_REMOTE_NAME_UNHANDLED_VAR_1}
