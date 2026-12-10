<!--
name: 'Tool Result: Built-in gh PR merge example'
description: >-
  Instead-of line in the built-in gh refusal for `gh pr merge`: gh api -X PUT
  ${}/pulls/<number>/merge -f merge_method=squash
ccVersion: 2.1.340
-->
gh api -X PUT repos/{owner}/{repo}/pulls/<number>/merge -f merge_method=squash
