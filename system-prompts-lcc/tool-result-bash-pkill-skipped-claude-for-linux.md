<!--
name: 'Bash pkill: skipped Claude for Linux PID'
description: >-
  stderr printed by the shell-snapshot pkill wrapper on Linux when it skips the
  Claude desktop process.
ccVersion: 2.1.334
-->
echo "pkill: skipped PID $0 to keep Claude for Linux running." >&2
