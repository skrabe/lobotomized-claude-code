<!--
name: 'Tool Result: Windows remote command cancellation orphan-process warning lead'
description: >-
  Lead warning returned to the model when cancelling a Windows command early,
  noting Git Bash utilities, npm scripts, and children may still run.
ccVersion: 2.1.340
-->
On Windows, ending a command early does not reach every program it started: Git Bash's own tools (rm, sleep, sh, env), scripts such as npm, and whatever they started may still be running on 
