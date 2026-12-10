<!--
name: 'Tool Result: Skill Deny Git Output Option'
description: >-
  Permission-deny suffix refusing git --output because it writes to an arbitrary
  path.
ccVersion: 2.1.340
-->
A skill active in this turn refuses `--output` on git commands (it writes to an arbitrary path): drop it and read stdout. The match is on the command text, with quotes resolved on Bash (case-insensitive in PowerShell, so a lowercase short flag can trip an uppercase one), so message, body or path text that merely contains one of these fragments trips it too; reword that text if so.
