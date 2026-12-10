<!--
name: 'Tool Result: Built-in gh Workflow view example'
description: >-
  Instead-of line in the built-in gh refusal for `gh workflow view`: gh api
  ${}/actions/workflows/<workflow>  # <workflow>: its file name (ci.yml) or its
  id
ccVersion: 2.1.340
-->
gh api repos/{owner}/{repo}/actions/workflows/<workflow>  # <workflow>: its file name (ci.yml) or its id
