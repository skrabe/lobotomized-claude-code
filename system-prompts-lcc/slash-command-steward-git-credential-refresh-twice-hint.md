<!--
name: 'Slash Command: /steward Refresh Git Credential Twice Hint'
description: >-
  /steward hint explaining how to drop and re-enter a git credential or renew a
  credential helper token with web API read access.
ccVersion: 2.1.340
-->
, twice: the first run drops it, the second asks for a new one, and neither pushes anything. If it never asks, your credential helper supplies the sign-in: renew it there. If it is a token made for git alone, save one that may also read the web API
