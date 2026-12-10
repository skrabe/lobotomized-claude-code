<!--
name: 'Tool Result: Skill Deny Git Commit Disallowed Options'
description: >-
  Permission-deny suffix explaining which git commit options a skill refuses and
  to pass -m inline.
ccVersion: 2.1.340
variables:
  - TOOL_RESULT_SKILL_DENY_GIT_COMMIT_DISALLOWED_OPTIONS_VAR_1
  - TOOL_RESULT_SKILL_DENY_GIT_COMMIT_DISALLOWED_OPTIONS_VAR_2
-->
A skill active in this turn refuses \`git commit\` options that read the message from a file or template, skip hooks, amend, reuse a message or allow an empty commit (tokens starting \`--fil\`, \`--te\`, \`--pathspec-fr\`, \`--no-veri\`, \`--no-g\`, \`--am\`, \`--allow-empty\`, \`--reu\`, \`--ree\`, \` -F\`, \` -t\`). The option is refused, not the commit: pass the message inline with \`-m\` as the skill's example shows. The match is on the command text, with quotes resolved on Bash (case-insensitive in PowerShell, so a lowercase short flag can trip an uppercase one), so message, body or path text that merely contains one of these fragments trips it too; reword that text if so. If the user explicitly asked for the refused form, say it cannot run inside this skill instead of substituting something else or routing it through another tool.${TOOL_RESULT_SKILL_DENY_GIT_COMMIT_DISALLOWED_OPTIONS_VAR_1} ${TOOL_RESULT_SKILL_DENY_GIT_COMMIT_DISALLOWED_OPTIONS_VAR_2}
