<!--
name: Agent Type Denied By Permission Rule Content
description: >-
  Agent tool result when the requested subagent type is denied by a permission
  rule, quoting the rule content and its source
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_AGENT_TYPE_DENIED_BY_PERMISSION_RULE_CONTENT_VAR_0
  - TOOL_RESULT_AGENT_TYPE_DENIED_BY_PERMISSION_RULE_CONTENT_VAR_1
  - TOOL_RESULT_AGENT_TYPE_DENIED_BY_PERMISSION_RULE_CONTENT_VAR_2
-->
Agent type '${TOOL_RESULT_AGENT_TYPE_DENIED_BY_PERMISSION_RULE_CONTENT_VAR_0}' has been denied by permission rule '${TOOL_RESULT_AGENT_TYPE_DENIED_BY_PERMISSION_RULE_CONTENT_VAR_1}(${TOOL_RESULT_AGENT_TYPE_DENIED_BY_PERMISSION_RULE_CONTENT_VAR_2.ruleValue.ruleContent})' from ${TOOL_RESULT_AGENT_TYPE_DENIED_BY_PERMISSION_RULE_CONTENT_VAR_2.source}.
