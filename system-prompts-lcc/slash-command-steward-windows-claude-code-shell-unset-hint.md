<!--
name: 'Slash Command: /steward Unset CLAUDE_CODE_SHELL on Windows Hint'
description: >-
  /steward preflight refusal explaining CLAUDE_CODE_SHELL may switch Bash away
  from Git for Windows' bash and instructing to unset it to watch.
ccVersion: 2.1.340
-->
CLAUDE_CODE_SHELL is set, so the Bash tool may run another shell than Git for Windows' bash, the only one whose folders a watch's checks know. To watch, unset it, in Windows' environment variables or in an env block in Claude Code's settings, 
