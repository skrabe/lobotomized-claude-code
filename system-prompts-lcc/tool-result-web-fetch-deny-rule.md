<!--
name: 'Tool result: web fetch deny rule'
description: Says the fetch tool didn't fetch a host because a deny rule covers it
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_WEB_FETCH_DENY_RULE_VAR_0
  - TOOL_RESULT_WEB_FETCH_DENY_RULE_VAR_1
  - TOOL_RESULT_WEB_FETCH_DENY_RULE_VAR_2
  - TOOL_RESULT_WEB_FETCH_DENY_RULE_VAR_3
-->
${TOOL_RESULT_WEB_FETCH_DENY_RULE_VAR_0.name} didn't fetch ${TOOL_RESULT_WEB_FETCH_DENY_RULE_VAR_1.parse(TOOL_RESULT_WEB_FETCH_DENY_RULE_VAR_2)?.TOOL_RESULT_WEB_FETCH_DENY_RULE_VAR_3}: a deny rule in the repository's or this machine's Claude Code settings covers it. Retrying won't help.
