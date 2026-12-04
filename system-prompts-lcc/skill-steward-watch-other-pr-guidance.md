<!--
name: 'Skill: Steward watch other PR guidance'
description: >-
  Explains how to check out or open a worktree to watch another pull request, or
  run /ship
ccVersion: 2.1.336
variables:
  - SKILL_STEWARD_WATCH_OTHER_PR_GUIDANCE_VAR_0
  - SKILL_STEWARD_WATCH_OTHER_PR_GUIDANCE_VAR_1
  - SKILL_STEWARD_WATCH_OTHER_PR_GUIDANCE_VAR_2
-->
${SKILL_STEWARD_WATCH_OTHER_PR_GUIDANCE_VAR_0!==void 0?`To watch it, run gh pr checkout ${SKILL_STEWARD_WATCH_OTHER_PR_GUIDANCE_VAR_0.pr}, or start Claude Code in a worktree that has that branch checked out. Then run /${SKILL_STEWARD_WATCH_OTHER_PR_GUIDANCE_VAR_1} ${SKILL_STEWARD_WATCH_OTHER_PR_GUIDANCE_VAR_0.pr}${SKILL_STEWARD_WATCH_OTHER_PR_GUIDANCE_VAR_2}.`:`To watch one, run gh pr checkout NUMBER, or start Claude Code in a worktree that has its branch checked out. Then run /${SKILL_STEWARD_WATCH_OTHER_PR_GUIDANCE_VAR_1} NUMBER${SKILL_STEWARD_WATCH_OTHER_PR_GUIDANCE_VAR_2}.`} If there's work here that needs its own pull request, run /ship.
