<!--
name: Agent Type Denied By Permission Rule
description: >-
  Task tool result when the requested subagent type is denied by a permission
  rule.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_AGENT_TYPE_DENIED_BY_PERMISSION_RULE_VAR_0
  - TOOL_RESULT_AGENT_TYPE_DENIED_BY_PERMISSION_RULE_VAR_1
  - TOOL_RESULT_AGENT_TYPE_DENIED_BY_PERMISSION_RULE_VAR_2
-->
Agent type '${TOOL_RESULT_AGENT_TYPE_DENIED_BY_PERMISSION_RULE_VAR_0.agentType}' has been denied by permission rule '${TOOL_RESULT_AGENT_TYPE_DENIED_BY_PERMISSION_RULE_VAR_1}(${TOOL_RESULT_AGENT_TYPE_DENIED_BY_PERMISSION_RULE_VAR_2.ruleValue.ruleContent})' from ${TOOL_RESULT_AGENT_TYPE_DENIED_BY_PERMISSION_RULE_VAR_2.source}.
