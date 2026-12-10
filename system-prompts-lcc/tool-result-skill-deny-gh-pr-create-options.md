<!--
name: 'Tool Result: Skill Deny Gh Pr Create Options'
description: >-
  Permission-deny suffix for refused gh pr create flags, telling the model to
  retry with inline title and body.
ccVersion: 2.1.340
variables:
  - TOOL_RESULT_SKILL_DENY_GH_PR_CREATE_OPTIONS_VAR_1
  - TOOL_RESULT_SKILL_DENY_GH_PR_CREATE_OPTIONS_VAR_2
-->
A skill active in this turn runs \`gh pr create\` only in its instructed form and refuses \`--repo\`/\`-R\`, \`--head\`/\`-H\`, \`--body-file\`/\`-F\` and \`--recover\` on it. The option is refused, not opening the pull request: re-run it with the title and body passed inline as the skill's example shows; that retry is the intended fix, not a workaround. The match is on the command text, with quotes resolved on Bash (case-insensitive in PowerShell, so a lowercase short flag can trip an uppercase one), so message, body or path text that merely contains one of these fragments trips it too; reword that text if so. If the user explicitly asked for the refused form, say it cannot run inside this skill instead of substituting something else or routing it through another tool.${TOOL_RESULT_SKILL_DENY_GH_PR_CREATE_OPTIONS_VAR_1} ${TOOL_RESULT_SKILL_DENY_GH_PR_CREATE_OPTIONS_VAR_2}
