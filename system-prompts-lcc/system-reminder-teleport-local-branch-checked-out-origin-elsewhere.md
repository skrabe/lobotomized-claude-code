<!--
name: 'Teleport: local branch checked out instead'
description: >-
  Teleport resume reminder: the local branch of that name is checked out,
  nothing fetched because origin points elsewhere.
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_TELEPORT_LOCAL_BRANCH_CHECKED_OUT_ORIGIN_ELSEWHERE_VAR_0
  - SYSTEM_REMINDER_TELEPORT_LOCAL_BRANCH_CHECKED_OUT_ORIGIN_ELSEWHERE_VAR_1
-->


The local branch named ${SYSTEM_REMINDER_TELEPORT_LOCAL_BRANCH_CHECKED_OUT_ORIGIN_ELSEWHERE_VAR_0(SYSTEM_REMINDER_TELEPORT_LOCAL_BRANCH_CHECKED_OUT_ORIGIN_ELSEWHERE_VAR_1.branch)} is checked out, not the cloud session's copy. Nothing was fetched, because origin fetches from another repository than that session's, so it may lack that session's latest commits. Do not fetch that branch from origin; if the task needs those commits, ask the user.
