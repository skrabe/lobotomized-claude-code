<!--
name: 'Tool Result: Built-in gh PR diff example'
description: >-
  Instead-of line in the built-in gh refusal for `gh pr diff`: gh api
  ${}/pulls/<number> -H 'Accept: application/vnd.github.diff'
ccVersion: 2.1.340
-->
gh api repos/{owner}/{repo}/pulls/<number> -H 'Accept: application/vnd.github.diff'
