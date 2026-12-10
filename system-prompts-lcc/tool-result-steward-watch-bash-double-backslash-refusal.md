<!--
name: 'Tool Result: /steward Bash refusal — double backslashes on Windows'
description: >-
  Steward Bash refusal telling the model that double backslashes break in
  Windows Git Bash and how to rewrite paths, patterns, and jq escapes.
ccVersion: 2.1.340
-->
the line holds two backslashes in a row, which don't reach Git Bash on Windows whole. Write it with single backslashes only: a path with / between its folders, a dot in a pattern as [.], a backslash in a jq string as \u005c, and a text in other words
