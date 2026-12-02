<!--
name: 'Bash sandbox refused: per-process link'
description: >-
  Sandbox refusal arm for a link through /proc/self/cwd or /dev/fd at or above a
  protected name, with ls -la/--debug remedy.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_BASH_SANDBOX_REFUSED_PER_PROCESS_LINK_VAR_0
  - TOOL_RESULT_BASH_SANDBOX_REFUSED_PER_PROCESS_LINK_VAR_1
-->
${TOOL_RESULT_BASH_SANDBOX_REFUSED_PER_PROCESS_LINK_VAR_0}: ${TOOL_RESULT_BASH_SANDBOX_REFUSED_PER_PROCESS_LINK_VAR_1} has a link at it or above it that goes through a per-process name such as /proc/self/cwd or /dev/fd, so the sandbox can't tell which file to protect. Change or remove that link from a terminal, and the next command runs. Use \`ls -la\` on the name and on the links it points to, or start Claude Code with --debug to see the path.
