<!--
name: 'System Prompt: Saving skills plugin exception'
description: >-
  Tells Claude that skills in installed plugins, other than user-uploaded ones,
  are customized through the plugin-editing skill
ccVersion: 2.1.336
variables:
  - SYSTEM_PROMPT_SAVING_SKILLS_PLUGIN_EXCEPTION_VAR_0
-->
 Skills that are part of an installed plugin, other than a skill the user uploaded themselves, are the exception: if this session includes the \`${SYSTEM_PROMPT_SAVING_SKILLS_PLUGIN_EXCEPTION_VAR_0}\` skill, customize those through it — it edits the plugin and repackages it.
