<!--
name: 'Skill: Steward typed line only'
description: >-
  Says nothing started: the command starts only from a typed line, not from
  claude -p or a program, and notes when a custom command of that name is
  shadowed
ccVersion: 2.1.334
variables:
  - SKILL_STEWARD_TYPED_LINE_ONLY_VAR_0
  - SKILL_STEWARD_TYPED_LINE_ONLY_VAR_3
  - SKILL_STEWARD_TYPED_LINE_ONLY_VAR_1
-->
Nothing started. ${SKILL_STEWARD_TYPED_LINE_ONLY_VAR_0===void 0?"":`A custom /${SKILL_STEWARD_TYPED_LINE_ONLY_VAR_0} isn't loaded, because Claude Code has a built-in command of that name. To use the custom one, rename it, or keep its name and set CLAUDE_CODE_DISABLE_SHIP=1, which turns off the built-in /ship and /steward. Then restart Claude Code.${SKILL_STEWARD_TYPED_LINE_ONLY_VAR_3===void 0?"":` Or, to turn off only the built-in /ship, ${SKILL_STEWARD_TYPED_LINE_ONLY_VAR_3} in a settings file, then restart.`} The built-in `}${SKILL_STEWARD_TYPED_LINE_ONLY_VAR_1} starts only from a line that you type, not from claude -p or a program.
