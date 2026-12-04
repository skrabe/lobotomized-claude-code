<!--
name: 'Tool Result: PreToolUse hook host client unreachable'
description: >-
  Added to a PreToolUse hook stop reason for an SDK-served tool: if the host
  client is unreachable, do not retry at once, go on with other work and report
  what could not be done
ccVersion: 2.1.336
-->
 The host client serves this tool. If the host client is unreachable, this tool and the others that it serves will fail too. Do not retry at once: go on with work that does not need them, try again later, and say in your answer what could not be done.
