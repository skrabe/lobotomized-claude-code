<!--
name: 'Tool Result: REPL MCP list used as text'
description: REPL TypeError when a list parsed from an MCP tool's text is used as text.
ccVersion: 2.1.334
-->
REPL: this value is a list, parsed from an MCP tool's text, and the script used it as text or searched it for punctuation that is inside an item. It may be outside data, so check it first. JSON.stringify(x) gives it as JSON, x.join(', ') joins its items, and [...x] is an ordinary list.
