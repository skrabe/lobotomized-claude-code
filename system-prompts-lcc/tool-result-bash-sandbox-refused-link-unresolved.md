<!--
name: 'Bash sandbox refused: link could not be resolved'
description: >-
  Sandbox refusal arm when Claude Code could not work out where a protected name
  leads; tells how to fix the link.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_BASH_SANDBOX_REFUSED_LINK_UNRESOLVED_VAR_0
  - TOOL_RESULT_BASH_SANDBOX_REFUSED_LINK_UNRESOLVED_VAR_1
-->
${TOOL_RESULT_BASH_SANDBOX_REFUSED_LINK_UNRESOLVED_VAR_0}: Claude Code could not work out where ${TOOL_RESULT_BASH_SANDBOX_REFUSED_LINK_UNRESOLVED_VAR_1} leads, so the sandbox can't tell which file to protect. If a link stands at or above it, change or remove that link from a terminal; the next command checks again. Start Claude Code with --debug to see the path.
