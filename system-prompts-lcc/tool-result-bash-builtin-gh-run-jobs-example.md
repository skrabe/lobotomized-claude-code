<!--
name: 'Tool Result: Built-in gh Run jobs example'
description: >-
  Instead-of line in the built-in gh refusal for `gh run view` (jobs and steps):
  gh api ${}/actions/runs/<run-id>/jobs  # its jobs and their steps
ccVersion: 2.1.340
-->
gh api repos/{owner}/{repo}/actions/runs/<run-id>/jobs  # its jobs and their steps
