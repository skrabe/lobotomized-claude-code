<!--
name: 'Slash Command: /steward Windows Git Bash jq Escape Hint'
description: >-
  /steward hint explaining Git Bash on Windows can rewrite / or " in jq filters
  passed to gh and instructing to use \u002f and \u0022.
ccVersion: 2.1.340
-->
 (on Windows a / or a \" inside a string of the jq filter may be why: Git Bash can rewrite it on the way to gh. Write \u002f for the /, as in split("\u002f"), and \u0022 for the \")
