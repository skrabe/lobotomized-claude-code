<!--
name: 'Computer use skill: now enabled'
description: >-
  Computer-use skill text that the tools are now available, how to load them
  with ToolSearch select, then continue starting with request_access.
ccVersion: 2.1.336
variables:
  - SKILL_COMPUTER_USE_NOW_ENABLED_LOAD_TOOLS_VAR_0
-->
Computer use is on, and the mcp__computer-use__* tools are now available in this session. If they are deferred, load them with ToolSearch before calling them, in one call: query "select:mcp__computer-use__request_access,mcp__computer-use__${SKILL_COMPUTER_USE_NOW_ENABLED_LOAD_TOOLS_VAR_0().backgroundOffered===!0?"app_screenshot,mcp__computer-use__app_click,mcp__computer-use__app_type,mcp__computer-use__app_key":"screenshot,mcp__computer-use__left_click,mcp__computer-use__type,mcp__computer-use__key"}". Then continue the user's task, starting with request_access for the apps it needs.
