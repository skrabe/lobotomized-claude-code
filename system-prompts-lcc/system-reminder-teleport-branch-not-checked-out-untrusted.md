<!--
name: 'Teleport: branch not checked out (untrusted)'
description: >-
  Teleport resume reminder: cloud branch not checked out because the folder is
  not trusted.
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_TELEPORT_BRANCH_NOT_CHECKED_OUT_UNTRUSTED_VAR_0
  - SYSTEM_REMINDER_TELEPORT_BRANCH_NOT_CHECKED_OUT_UNTRUSTED_VAR_1
-->


The cloud session's branch ${SYSTEM_REMINDER_TELEPORT_BRANCH_NOT_CHECKED_OUT_UNTRUSTED_VAR_0(SYSTEM_REMINDER_TELEPORT_BRANCH_NOT_CHECKED_OUT_UNTRUSTED_VAR_1.branch)} was not checked out, because this folder isn't trusted here, and its git settings can start programs on the user's computer. This folder may lack that session's work. The user was told why. Do not fetch that branch or switch to it yourself; if the task needs it, ask the user.
