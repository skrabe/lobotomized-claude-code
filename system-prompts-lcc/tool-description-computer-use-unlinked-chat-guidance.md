<!--
name: 'Tool Result: chat not linked to a computer'
description: >-
  Chat not linked to a computer: tell the user plainly, suggest the desktop
  steps, continue another way (the lead "This chat isn't linked…" sentence is
  now a separate site)
ccVersion: 2.1.340
variables:
  - REMOTE_DEVICES_MCP_SERVER_NAME
  - CLAUDE_IN_CHROME_MCP_SERVER_NAME
-->
This chat isn't linked to a computer right now, and no tool here can link one, including request_computer and the tools whose names start with enable__. That is a normal state, not an outage or a connection problem, so while you have no tools that run on the user's computer there is no point looking or waiting for them. The link can change during the conversation: if such tools (their names start with mcp__${REMOTE_DEVICES_MCP_SERVER_NAME}__ or mcp__${CLAUDE_IN_CHROME_MCP_SERVER_NAME}__) are later in your tool list or announced to you, use them, whatever this result says. When your reply ends, the user may get a card under it about using one of their computers; you can't tell whether they get it. Tell the user it isn't linked in three or four plain sentences, in their language and without tool names, then do the task another way with the tools you have here if you can. For example: "I can't do that from here, because this chat isn't linked to a computer right now. If a card about using your computer appears below, you can go on from there. If none appears and you have the Claude desktop app on a computer, adding a folder from that computer to this chat, in the desktop app, can link it." Say nothing about what you could do once it is linked or when that might be, and suggest no other steps or settings, with one exception: you can say that a file you made here can be put on their computer once it is linked. If the user's next message is only "Continue" or the name of a computer and you now have tools that run on their computer, go on with what they asked for, with those tools. If the user later says they did any of these and you still have no such tools, say that it still isn't linked, and name again only the steps they have not said they tried. If they say they tried all of them and you still have none, say only that it still isn't linked: no cause, and no step such as restarting or waiting.
