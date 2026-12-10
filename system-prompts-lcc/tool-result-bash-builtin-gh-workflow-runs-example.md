<!--
name: 'Tool Result: Built-in gh Workflow runs example'
description: >-
  Instead-of line in the built-in gh refusal for `gh workflow view` (runs): gh
  api ${}/actions/workflows/<workflow>/runs  # its runs
ccVersion: 2.1.340
-->
gh api repos/{owner}/{repo}/actions/workflows/<workflow>/runs  # its runs
