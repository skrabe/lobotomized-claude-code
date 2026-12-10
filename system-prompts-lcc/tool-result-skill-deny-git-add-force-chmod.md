<!--
name: 'Tool Result: Skill Deny Git Add Force Chmod'
description: >-
  Permission-deny suffix refusing git add --force/--chmod so ignored files are
  not staged.
ccVersion: 2.1.340
variables:
  - TOOL_RESULT_SKILL_DENY_GIT_ADD_FORCE_CHMOD_VAR_1
  - TOOL_RESULT_SKILL_DENY_GIT_ADD_FORCE_CHMOD_VAR_2
-->
A skill active in this turn refuses \`git add\` with \`--force\`/\`-f\` (it stages ignored files such as \`.env\`) or \`--chmod\` (tokens starting \`--f\`, \`-f\`, \`--c\`): stage the paths by name without the option. The match is on the command text, with quotes resolved on Bash (case-insensitive in PowerShell, so a lowercase short flag can trip an uppercase one), so message, body or path text that merely contains one of these fragments trips it too; reword that text if so. If the user explicitly asked for the refused form, say it cannot run inside this skill instead of substituting something else or routing it through another tool.${TOOL_RESULT_SKILL_DENY_GIT_ADD_FORCE_CHMOD_VAR_1} ${TOOL_RESULT_SKILL_DENY_GIT_ADD_FORCE_CHMOD_VAR_2}
