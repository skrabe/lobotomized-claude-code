<!--
name: 'Tool Result: Built-in gh Run view example'
description: >-
  Instead-of line in the built-in gh refusal for `gh run view` / `gh run watch`:
  gh api ${}/actions/runs/<run-id>
ccVersion: 2.1.340
-->
gh api repos/{owner}/{repo}/actions/runs/<run-id>
