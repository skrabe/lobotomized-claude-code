<!--
name: 'Bash: sandbox exclusion ${VAR} hint'
description: >-
  Tail of the sandbox-exclusion note suggesting writing variables as ${VAR} to
  run outside the sandbox.
ccVersion: 2.1.340
-->
This command matches a sandbox exclusion but ran in the sandbox, because Claude Code can't be sure how the shell reads it. If the sandbox blocked something the task needs, writing each variable as ${VAR} runs the command outside the sandbox; zsh then reads no subscript or :modifier after it.
