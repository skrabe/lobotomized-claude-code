<!--
name: 'Data: import skill contains nested .claude/skills folder'
description: >-
  Skip reason from /import when a skill directory contains a .claude/skills
  folder whose skills, hooks, permissions and shell commands Claude Code would
  load.
ccVersion: 2.1.334
variables:
  - DATA_IMPORT_SKILL_CONTAINS_NESTED_CLAUDE_SKILLS_FOLDER_VAR_0
  - DATA_IMPORT_SKILL_CONTAINS_NESTED_CLAUDE_SKILLS_FOLDER_VAR_1
  - DATA_IMPORT_SKILL_CONTAINS_NESTED_CLAUDE_SKILLS_FOLDER_VAR_2
-->
${DATA_IMPORT_SKILL_CONTAINS_NESTED_CLAUDE_SKILLS_FOLDER_VAR_0}: not imported. It contains ${DATA_IMPORT_SKILL_CONTAINS_NESTED_CLAUDE_SKILLS_FOLDER_VAR_1==="user"?`\`${DATA_IMPORT_SKILL_CONTAINS_NESTED_CLAUDE_SKILLS_FOLDER_VAR_2}/\``:"a `.claude/skills/` folder somewhere inside it"}, and Claude Code would load the skills in that folder, along with any hooks, tool permissions and shell commands they define. Remove that folder and import again, or review it and copy the skill by hand.
