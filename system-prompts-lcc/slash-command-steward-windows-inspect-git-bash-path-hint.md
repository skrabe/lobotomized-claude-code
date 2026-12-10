<!--
name: 'Slash Command: /steward Windows Inspect Git Bash PATH Hint'
description: >-
  /steward hint providing a shell one-liner to number $PATH entries and check
  ~/.bashrc, ~/.bash_profile, or CLAUDE_ENV_FILE.
ccVersion: 2.1.340
-->
Windows' own PATH may not show it. To see the list with its numbers, type ! n=0; IFS=:; for p in $PATH; do echo $((++n)) "$p"; done here. Look for a line that adds to PATH in ~/.bashrc and ~/.bash_profile, or in what a Claude Code hook writes through CLAUDE_ENV_FILE. Take 
