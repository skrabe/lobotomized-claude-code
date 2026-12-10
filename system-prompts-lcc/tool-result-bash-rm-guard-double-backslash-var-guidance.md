<!--
name: 'Tool Result: Bash Double-Backslash Variable Expansion Guidance'
description: >-
  Bash refusal explanation showing how a variable after doubled backslashes
  expands in bash and instructing the model to use forward slashes, single
  quotes, or quoted heredocs.
ccVersion: 2.1.340
-->
 follows a pair of backslashes, so bash would replace it with its value. If that is empty, a path stops at the folder before it. For bash's value in a path, use a forward slash, as in App/${name:?}. To pass it on as text, to PowerShell for example, put that text in single quotes. In a here-document, quote its word instead, as in <<'END'.
