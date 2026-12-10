<!--
name: 'Tool Result: Skill Deny Gh Pr Edit Options'
description: Permission-deny suffix for refused gh pr edit flags and URL selectors.
ccVersion: 2.1.340
variables:
  - TOOL_RESULT_SKILL_DENY_GH_PR_EDIT_OPTIONS_VAR_1
  - TOOL_RESULT_SKILL_DENY_GH_PR_EDIT_OPTIONS_VAR_2
-->
A skill active in this turn refuses \`gh pr edit\` with \`--repo\`/\`-R\`, \`--body-file\`/\`-F\`, \`--base\`/\`-B\` or a URL selector: edit the current branch's PR with the title and body passed inline and no selector. The match is on the command text, with quotes resolved on Bash (case-insensitive in PowerShell, so a lowercase short flag can trip an uppercase one), so message, body or path text that merely contains one of these fragments trips it too; reword that text if so. If the user explicitly asked for the refused form, say it cannot run inside this skill instead of substituting something else or routing it through another tool.${TOOL_RESULT_SKILL_DENY_GH_PR_EDIT_OPTIONS_VAR_1} ${TOOL_RESULT_SKILL_DENY_GH_PR_EDIT_OPTIONS_VAR_2}
