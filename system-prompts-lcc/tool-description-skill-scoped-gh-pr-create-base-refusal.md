<!--
name: 'Tool Description: Skill-scoped PowerShell gh pr create --base refusal'
description: >-
  Explains that an active skill refuses --base/-B on gh pr create in PowerShell
  because -b collides with --body, and to retry with --body spelled out.
ccVersion: 2.1.340
variables:
  - TOOL_DESCRIPTION_SKILL_SCOPED_GH_PR_CREATE_BASE_REFUSAL_VAR_1
  - TOOL_DESCRIPTION_SKILL_SCOPED_GH_PR_CREATE_BASE_REFUSAL_VAR_2
-->
A skill active in this turn refuses \`--base\`/\`-B\` on \`gh pr create\` in PowerShell, where the \`-b\` short form of \`--body\` trips it too: spell it \`--body\`. The option is refused, not opening the pull request: if the default branch is the intended target, re-run it without \`--base\`, with the title and body passed inline as the skill's example shows, and the pull request opens against it. The match is on the command text, with quotes resolved on Bash (case-insensitive in PowerShell, so a lowercase short flag can trip an uppercase one), so message, body or path text that merely contains one of these fragments trips it too; reword that text if so. If the user explicitly asked for the refused form, say it cannot run inside this skill instead of substituting something else or routing it through another tool.${TOOL_DESCRIPTION_SKILL_SCOPED_GH_PR_CREATE_BASE_REFUSAL_VAR_1} ${TOOL_DESCRIPTION_SKILL_SCOPED_GH_PR_CREATE_BASE_REFUSAL_VAR_2}
