<!--
name: 'Tool Description: Propose Skills (Full)'
description: >-
  Full prompt() body of the propose_skills tool, sent to the model as the tool's
  description with usage rules (max 3 proposals, render-only, no re-proposing).
ccVersion: 2.1.340
variables:
  - TOOL_DESCRIPTION_PROPOSE_SKILLS_2_VAR_0
  - TOOL_DESCRIPTION_PROPOSE_SKILLS_2_VAR_1
  - TOOL_DESCRIPTION_PROPOSE_SKILLS_2_VAR_2
  - TOOL_DESCRIPTION_PROPOSE_SKILLS_2_VAR_3
-->
Surface recurring multi-step procedures from this session as skill proposals. Render-only: the call shows a review card and the user saves from it; nothing is written. A proposal carries SKILL.md alone: saving it adds, changes or removes none of the skill's other files. To improve a skill, send only your changes as \`edits\`: the card shows the whole updated SKILL.md.

${TOOL_DESCRIPTION_PROPOSE_SKILLS_2_VAR_0?TOOL_DESCRIPTION_PROPOSE_SKILLS_2_VAR_1:TOOL_DESCRIPTION_PROPOSE_SKILLS_2_VAR_2}

Call once with all proposals (max 3), when the user asks to turn a workflow into a skill or when the same multi-step procedure has recurred and a skill would clearly save future work. Skip one-off tasks and proposals the user has already seen.

An improvement can only update one of the user's own skills, including one of theirs that this session lists as a plugin skill because they uploaded it to claude.ai; the tool tells you when a target is not theirs. The prefix \`${TOOL_DESCRIPTION_PROPOSE_SKILLS_2_VAR_3}:\` does not indicate ownership — both the user's skills and built-in ones can appear under it — so do not refuse a requested change based on how a skill is listed; read its current text and proceed. Another plugin's skill or a built-in one can't be updated from the card. To customize one of those with this tool, propose it as a new skill under a name of its own — not the original's name, even without its plugin prefix — with a description that says when to use it instead of the original: both stay listed, and the description decides which one is used.
