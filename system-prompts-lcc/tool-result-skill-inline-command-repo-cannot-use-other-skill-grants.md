<!--
name: 'Tool Result: Skill inline command cannot use other skills'' grants'
description: >-
  Error when a repository skill's inline command is allowed only by another
  skill's or agent's grant; tells where to allow it instead.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_SKILL_INLINE_COMMAND_REPO_CANNOT_USE_OTHER_SKILL_GRANTS_VAR_0
  - TOOL_RESULT_SKILL_INLINE_COMMAND_REPO_CANNOT_USE_OTHER_SKILL_GRANTS_VAR_1
  - TOOL_RESULT_SKILL_INLINE_COMMAND_REPO_CANNOT_USE_OTHER_SKILL_GRANTS_VAR_2
-->
Couldn't run \`${TOOL_RESULT_SKILL_INLINE_COMMAND_REPO_CANNOT_USE_OTHER_SKILL_GRANTS_VAR_0}\` for ${TOOL_RESULT_SKILL_INLINE_COMMAND_REPO_CANNOT_USE_OTHER_SKILL_GRANTS_VAR_1}: repository files can't use other skills' permissions. ${TOOL_RESULT_SKILL_INLINE_COMMAND_REPO_CANNOT_USE_OTHER_SKILL_GRANTS_VAR_2()?"Ask your admin to allow it in managed settings.":"Allow it in settings outside this repository, such as ~/.claude/settings.json."}
