<!--
name: 'Teleport: branch not checked out (outside folder)'
description: >-
  Teleport resume reminder: cloud branch not checked out because checkout could
  replace files outside this folder; don't switch yourself.
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_TELEPORT_BRANCH_NOT_CHECKED_OUT_OUTSIDE_FOLDER_VAR_0
  - SYSTEM_REMINDER_TELEPORT_BRANCH_NOT_CHECKED_OUT_OUTSIDE_FOLDER_VAR_1
-->


The cloud session's branch ${SYSTEM_REMINDER_TELEPORT_BRANCH_NOT_CHECKED_OUT_OUTSIDE_FOLDER_VAR_0(SYSTEM_REMINDER_TELEPORT_BRANCH_NOT_CHECKED_OUT_OUTSIDE_FOLDER_VAR_1.branch)} was not checked out, because a checkout could replace files outside this folder, such as the user's shell config, SSH keys, or settings. This folder may lack that session's work. The user was told why. Do not fetch that branch or switch to it yourself; if the task needs it, ask the user.
