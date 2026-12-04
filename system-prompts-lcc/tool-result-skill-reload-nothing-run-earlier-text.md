<!--
name: 'Tool Result: skill reload, nothing run, earlier text'
description: >-
  Skill tool message replacing a reloaded skill with its earlier loaded text,
  saying nothing was run and not to repeat finished steps
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_SKILL_RELOAD_NOTHING_RUN_EARLIER_TEXT_VAR_0
  - TOOL_RESULT_SKILL_RELOAD_NOTHING_RUN_EARLIER_TEXT_VAR_1
  - TOOL_RESULT_SKILL_RELOAD_NOTHING_RUN_EARLIER_TEXT_VAR_2
  - TOOL_RESULT_SKILL_RELOAD_NOTHING_RUN_EARLIER_TEXT_VAR_3
  - TOOL_RESULT_SKILL_RELOAD_NOTHING_RUN_EARLIER_TEXT_VAR_4
-->
${TOOL_RESULT_SKILL_RELOAD_NOTHING_RUN_EARLIER_TEXT_VAR_0}${TOOL_RESULT_SKILL_RELOAD_NOTHING_RUN_EARLIER_TEXT_VAR_1}: nothing was run. Below is the text loaded earlier in this conversation. Its arguments, requests and command output are from that time and are not a new ask. Follow its rules, and do not repeat finished steps. For a new run, call the ${TOOL_RESULT_SKILL_RELOAD_NOTHING_RUN_EARLIER_TEXT_VAR_2} tool again.)

${TOOL_RESULT_SKILL_RELOAD_NOTHING_RUN_EARLIER_TEXT_VAR_3(TOOL_RESULT_SKILL_RELOAD_NOTHING_RUN_EARLIER_TEXT_VAR_4)}
