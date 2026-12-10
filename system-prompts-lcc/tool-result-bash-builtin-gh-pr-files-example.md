<!--
name: 'Tool Result: Built-in gh PR files example'
description: >-
  Instead-of line in the built-in gh refusal for `gh pr diff` (per-file
  patches): gh api ${}/pulls/<number>/files  # one patch per file
ccVersion: 2.1.340
-->
gh api repos/{owner}/{repo}/pulls/<number>/files  # one patch per file
