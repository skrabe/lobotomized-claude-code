<!--
name: "Tool Description: ToolSearch usage"
description: "Tool Description: ToolSearch usage"
ccVersion: 2.1.355
-->
 It returns the full definitions of the matching tools, and from then on you call them like any other tool.

Query forms:
- "select:Read,Edit,Grep" — fetch these exact tools by name
- "notebook jupyter" — keyword search, up to max_results best matches
- "+slack send" — require "slack" in the name, rank by remaining terms
