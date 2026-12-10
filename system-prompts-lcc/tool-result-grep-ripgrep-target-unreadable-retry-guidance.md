<!--
name: 'Tool Result: Grep ripgrep target unreadable retry guidance'
description: >-
  Guidance appended when ripgrep could not read its target for a non-permission
  reason: retry once, then tell the user, and do not fall back to a shell
  recursive search
ccVersion: 2.1.340
-->
Run the search once more. If it fails again, tell the user that the search is failing. Do not run a recursive search in the shell instead (for example grep -r, find or rg): it can also reach other files, which this tool is set to leave out.
