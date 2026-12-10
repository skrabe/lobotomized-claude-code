<!--
name: 'Skill: Run Workflow Agent Concurrency Cap Available CPUs'
description: >-
  Workflow reference tail clause stating the default concurrency cap of min(16,
  max(2, available CPUs - 2)) per workflow.
ccVersion: 2.1.340
-->
per workflow at min(16, max(2, available CPUs - 2)) at a time by default
