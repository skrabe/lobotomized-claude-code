<!--
name: 'Tool Description: Glob (with open-ended-search Agent pointer)'
description: >-
  Full Glob tool description — the four base bullets plus the note to use the
  Agent tool for open-ended searches needing multiple rounds of globbing and
  grepping.
ccVersion: 2.1.346
variables:
  - TOOL_DESCRIPTION_GLOB_OPEN_ENDED_SEARCH_USE_AGENT_VAR_1
-->

- Fast file pattern matching tool that works with any codebase size
- Supports glob patterns like "**/*.js" or "src/**/*.ts"
- Returns matching file paths sorted by modification time, oldest first
- For multi-round open-ended search, use the ${TOOL_DESCRIPTION_GLOB_OPEN_ENDED_SEARCH_USE_AGENT_VAR_1} tool instead (if available)
