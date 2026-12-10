<!--
name: >-
  Slash Command: /steward watch blocked — missing
  NoDefaultCurrentDirectoryInExePath
description: >-
  Blocker explanation emitted by /steward on Windows when
  NoDefaultCurrentDirectoryInExePath is unset.
ccVersion: 2.1.340
-->
this session's environment has lost the variable NoDefaultCurrentDirectoryInExePath, which Claude Code sets at startup, so Windows could start a program from this checkout in place of the one that was meant. To watch, remove whatever unsets it (such as an env block in Claude Code's settings), 
