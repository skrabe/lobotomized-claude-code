<!--
name: 'System Reminder: Steward nested repo refusal base review clause'
description: >-
  Base-merge clause listing what the user should read (unlanded branch commits
  and incoming changes) before merging themselves
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_STEWARD_NESTED_REPO_REFUSAL_BASE_REVIEW_CLAUSE_VAR_0
-->
what this branch holds that hasn't landed, including any commits that others pushed (git diff ${SYSTEM_REMINDER_STEWARD_NESTED_REPO_REFUSAL_BASE_REVIEW_CLAUSE_VAR_0}...HEAD), and what the merge brings (git diff HEAD...${SYSTEM_REMINDER_STEWARD_NESTED_REPO_REFUSAL_BASE_REVIEW_CLAUSE_VAR_0})
