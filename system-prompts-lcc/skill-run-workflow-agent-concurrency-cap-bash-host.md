<!--
name: 'Skill: Run Workflow Agent Concurrency Cap Bash Host'
description: >-
  Workflow reference note stating agent() calls are capped per workflow at
  min(16, max(2, Bash host CPUs - 2)) by default.
ccVersion: 2.1.340
-->
agent() calls are capped per workflow at min(16, max(2, CPUs where Bash runs - 2)) at a time by default
