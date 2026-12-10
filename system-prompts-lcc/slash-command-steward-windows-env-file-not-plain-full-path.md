<!--
name: 'Slash Command: /steward Windows Env File Path Not Plain Full Path'
description: >-
  /steward preflight check explaining a shell/gh/git config env var must be
  written as a plain drive-rooted path so Git Bash and Windows read the same
  file.
ccVersion: 2.1.340
-->
 names a file that your shell or gh starts from, or git's settings, and isn't written as a plain full path (from a drive, as in C:\folder\file, with no "..", "$" or quote). Git Bash may read another file than Windows does. Write it so, in Windows' environment variables or in an env block in Claude Code's settings, 
