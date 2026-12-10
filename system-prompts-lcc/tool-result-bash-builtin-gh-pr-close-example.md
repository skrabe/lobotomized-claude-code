<!--
name: 'Tool Result: Built-in gh PR close example'
description: >-
  Instead-of line in the built-in gh refusal for `gh pr close`: gh api -X PATCH
  ${}/pulls/<number> -f state=closed
ccVersion: 2.1.340
-->
gh api -X PATCH repos/{owner}/{repo}/pulls/<number> -f state=closed
