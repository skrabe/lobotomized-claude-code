<!--
name: 'Tool Result: Built-in gh Run cancel example'
description: >-
  Instead-of line in the built-in gh refusal for `gh run cancel`: gh api -X POST
  ${}/actions/runs/<run-id>/cancel
ccVersion: 2.1.340
-->
gh api -X POST repos/{owner}/{repo}/actions/runs/<run-id>/cancel
