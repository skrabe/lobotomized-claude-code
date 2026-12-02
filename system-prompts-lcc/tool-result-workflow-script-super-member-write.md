<!--
name: 'Tool result: workflow script super write unsupported'
description: >-
  Workflow script error naming the line that writes to a member of super, which
  workflow scripts don't support.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_WORKFLOW_SCRIPT_SUPER_MEMBER_WRITE_VAR_0
  - TOOL_RESULT_WORKFLOW_SCRIPT_SUPER_MEMBER_WRITE_VAR_1
-->
Line ${TOOL_RESULT_WORKFLOW_SCRIPT_SUPER_MEMBER_WRITE_VAR_0} of the script body (counted after the meta statement, if any) writes to a member of super, which workflow scripts do not support. ${TOOL_RESULT_WORKFLOW_SCRIPT_SUPER_MEMBER_WRITE_VAR_1}
