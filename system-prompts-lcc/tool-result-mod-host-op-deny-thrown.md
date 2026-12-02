<!--
name: Mod host op denied
description: >-
  Error thrown to a mod when a hook denied its host call, naming plugin, op and
  deny reason (with DENIED for fs.stat/exists).
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_MOD_HOST_OP_DENY_THROWN_VAR_0
  - TOOL_RESULT_MOD_HOST_OP_DENY_THROWN_VAR_1
  - TOOL_RESULT_MOD_HOST_OP_DENY_THROWN_VAR_2
  - TOOL_RESULT_MOD_HOST_OP_DENY_THROWN_VAR_3
-->
${TOOL_RESULT_MOD_HOST_OP_DENY_THROWN_VAR_0.plugin}: $.${TOOL_RESULT_MOD_HOST_OP_DENY_THROWN_VAR_1}: ${TOOL_RESULT_MOD_HOST_OP_DENY_THROWN_VAR_2.deny}${TOOL_RESULT_MOD_HOST_OP_DENY_THROWN_VAR_3?" failed: DENIED":""}
