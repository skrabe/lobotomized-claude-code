<!--
name: 'Skill: Steward no PR on branch, other PRs'
description: >-
  Says this branch has no open pull request and lists the user's open pull
  requests on other branches
ccVersion: 2.1.336
variables:
  - SKILL_STEWARD_NO_PR_BRANCH_OTHER_PRS_VAR_0
  - SKILL_STEWARD_NO_PR_BRANCH_OTHER_PRS_VAR_2
  - SKILL_STEWARD_NO_PR_BRANCH_OTHER_PRS_VAR_4
-->
This branch has no open pull request. Your open pull requests are on other branches: ${SKILL_STEWARD_NO_PR_BRANCH_OTHER_PRS_VAR_0.slice(0,3).map(({pr:SKILL_STEWARD_NO_PR_BRANCH_OTHER_PRS_VAR_2,headBranch:SKILL_STEWARD_NO_PR_BRANCH_OTHER_PRS_VAR_4})=>`#${SKILL_STEWARD_NO_PR_BRANCH_OTHER_PRS_VAR_2} on ${SKILL_STEWARD_NO_PR_BRANCH_OTHER_PRS_VAR_4}`).join(", ")}${SKILL_STEWARD_NO_PR_BRANCH_OTHER_PRS_VAR_0.length>3?", and more":""}.
