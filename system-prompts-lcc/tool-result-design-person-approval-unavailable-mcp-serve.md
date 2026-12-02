<!--
name: 'Tool Result: DesignSync step needs person approval under mcp serve'
description: >-
  finalize_plan/create_project not run because claude mcp serve can't take a
  person's approval
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_DESIGN_PERSON_APPROVAL_UNAVAILABLE_MCP_SERVE_VAR_0
-->
${TOOL_RESULT_DESIGN_PERSON_APPROVAL_UNAVAILABLE_MCP_SERVE_VAR_0.method} was not run: it needs a person's approval, and \`claude mcp serve\` can't take one. Retrying won't help. The user can run /design-sync in an interactive Claude Code session on this machine.
