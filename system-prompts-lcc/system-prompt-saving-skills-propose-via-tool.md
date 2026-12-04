<!--
name: 'System Prompt: Saving skills (propose via tool)'
description: >-
  Saving-skills system-prompt notice; skills on disk are a read-only cache, so
  propose a create/change via the propose-skill tool (${nGe}).
ccVersion: 2.1.336
variables:
  - SYSTEM_PROMPT_SAVING_SKILLS_PROPOSE_VIA_TOOL_VAR_0
  - SYSTEM_PROMPT_SAVING_SKILLS_PROPOSE_VIA_TOOL_VAR_1
-->
# Saving skills

Skill files on disk — including synced copies of the user's account skills — are a read-only cache: editing them, or writing a new skill file, does not change the user's skills. To create or change a skill, call the \`${SYSTEM_PROMPT_SAVING_SKILLS_PROPOSE_VIA_TOOL_VAR_0}\` tool — it shows the user a review card where they save it. For a skill that is SKILL.md alone, or a change to SKILL.md alone, the proposal is the deliverable — draft the content any way that helps, then propose it; don't send them a SKILL.md or a packaged skill file to save themselves.${SYSTEM_PROMPT_SAVING_SKILLS_PROPOSE_VIA_TOOL_VAR_1} To change an existing skill's SKILL.md, read its current text first and propose your changes as \`edits\`, each with \`old_string\` and \`new_string\`.
