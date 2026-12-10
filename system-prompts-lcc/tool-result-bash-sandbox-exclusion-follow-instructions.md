<!--
name: 'Bash: sandbox exclusion follow instructions'
description: >-
  Tail of the sandbox-exclusion note telling Claude to follow sandbox
  instructions and tell the user.
ccVersion: 2.1.340
-->
This command matches a sandbox exclusion but ran in the sandbox, because Claude Code can't be sure how the shell reads it. If the sandbox blocked something the task needs, follow the sandbox instructions without rewording the command, and tell the user that the exclusion did not apply.
