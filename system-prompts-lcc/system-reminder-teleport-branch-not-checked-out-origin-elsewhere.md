<!--
name: 'Teleport: branch not checked out (origin elsewhere)'
description: >-
  Teleport resume reminder: cloud branch not checked out because origin fetches
  from another repository.
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_TELEPORT_BRANCH_NOT_CHECKED_OUT_ORIGIN_ELSEWHERE_VAR_0
  - SYSTEM_REMINDER_TELEPORT_BRANCH_NOT_CHECKED_OUT_ORIGIN_ELSEWHERE_VAR_1
-->


The cloud session's branch ${SYSTEM_REMINDER_TELEPORT_BRANCH_NOT_CHECKED_OUT_ORIGIN_ELSEWHERE_VAR_0(SYSTEM_REMINDER_TELEPORT_BRANCH_NOT_CHECKED_OUT_ORIGIN_ELSEWHERE_VAR_1.branch)} was not checked out, because origin fetches from another repository than that session's, so a branch of that name on origin may be someone else's. This folder may lack that session's work. The user was shown how to get it. Do not fetch that branch from origin or switch to it yourself; if the task needs it, ask the user.
