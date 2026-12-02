<!--
name: 'Tool Result: Bash sandbox ssh-agent unreachable'
description: >-
  Note appended to a failed Bash command on Linux: the sandbox blocks Unix
  sockets so ssh cannot reach the ssh-agent.
ccVersion: 2.1.334
-->
On Linux this sandbox does not let commands open Unix sockets, so ssh cannot reach the ssh-agent and has no key from it to offer. That is a likely cause of the error above.
