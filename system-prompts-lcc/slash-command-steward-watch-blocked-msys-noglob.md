<!--
name: 'Slash Command: /steward watch blocked — MSYS disables glob'
description: >-
  Blocker explanation emitted by /steward on Windows when the MSYS env var
  disables Git Bash globbing.
ccVersion: 2.1.340
-->
this session's environment has a word in the variable MSYS that switches off Git Bash's glob option (noglob, -glob, glob: or glob=), and without that option Git Bash doesn't read a command as it is written. To watch, take that word out of MSYS (in Windows' environment variables, or in an env block in Claude Code's settings), 
