<!--
name: >-
  Tool Result: Artifact Login Blocked Remedy — ANTHROPIC_API_KEY Environment
  Variable
description: >-
  Remedy naming the exact steps to clear ANTHROPIC_API_KEY before a claude.ai
  login.
ccVersion: 2.1.340
-->
, and this session is authenticating with the ANTHROPIC_API_KEY environment variable, which takes precedence over a claude.ai account. Unset the ANTHROPIC_API_KEY environment variable, or claude /logout then say "No" to the API key approval before login. Then run /login and select "Claude account with subscription".
