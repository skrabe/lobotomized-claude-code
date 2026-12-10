<!--
name: 'Tool Result: Bash Windows nul File Created Warning'
description: >-
  Bash tool result warning telling the model a file named nul exists in the
  directory, to redirect to /dev/null instead, and to remove accidental nul
  files with rm.
ccVersion: 2.1.340
-->
A file named nul is in the folder this command started or ended in. A redirect to nul can create such a file, so use /dev/null to discard output. If a redirect made this file by mistake, delete it with rm from this shell: on Windows it stops git add and git clean, and del and Remove-Item can't remove it.
