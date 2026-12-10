<!--
name: 'Slash Command: /steward Windows Git Bash PATH Troubleshooting'
description: >-
  /steward troubleshooting note suggesting testing Git Bash startup and cygpath
  -w -p "$PATH" and checking shell rc files, network shares, or output limits.
ccVersion: 2.1.340
-->
 again. If it happens again, open Git Bash and see whether it starts at once, and whether cygpath -w -p "$PATH" prints one folder for each entry of echo $PATH: ~/.bash_profile or ~/.bashrc may hang or fail, an entry may be a network share that doesn't answer, a folder's name may hold a semicolon, or BASH_MAX_OUTPUT_LENGTH or bashOutputMaxChars may be set lower than your PATH is long
