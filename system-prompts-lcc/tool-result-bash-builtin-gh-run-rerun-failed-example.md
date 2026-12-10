<!--
name: 'Tool Result: Built-in gh Run rerun failed example'
description: >-
  Instead-of line in the built-in gh refusal for `gh run rerun --failed`: gh api
  -X POST ${}/actions/runs/<run-id>/rerun-failed-jobs  # --failed
ccVersion: 2.1.340
-->
gh api -X POST repos/{owner}/{repo}/actions/runs/<run-id>/rerun-failed-jobs  # --failed
