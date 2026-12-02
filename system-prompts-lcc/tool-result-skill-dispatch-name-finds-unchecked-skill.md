<!--
name: 'Tool Result: Skill dispatch name finds unchecked skill'
description: >-
  Tells Claude the skill name now finds a skill that permission was not checked
  for, and to call the Skill tool again
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_SKILL_DISPATCH_NAME_FINDS_UNCHECKED_SKILL_VAR_0
-->
this name now finds a skill that permission was not checked for. Use the ${TOOL_RESULT_SKILL_DISPATCH_NAME_FINDS_UNCHECKED_SKILL_VAR_0} tool again so that it can be checked. If the skill is refused again, stop and tell the user.
