<!--
name: 'System Prompt: Chrome Script Auto Mode Literal Values Example'
description: >-
  Guidance instructing the model that auto-mode Chrome scripts must contain only
  direct tool calls with literal values including tab IDs.
ccVersion: 2.1.340
-->
 In auto mode such a script has nothing but calls with every value written out, the tab ID too: const a = await tools['mcp__claude-in-chrome__navigate']({url: 'https://example.com', tabId: 123}); const b = await tools['mcp__claude-in-chrome__get_page_text']({tabId: 123}); [a, b]
