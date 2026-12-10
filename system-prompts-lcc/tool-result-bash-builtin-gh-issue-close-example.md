<!--
name: 'Tool Result: Built-in gh Issue close example'
description: >-
  Instead-of line in the built-in gh refusal for `gh issue close`: gh api -X
  PATCH ${}/issues/<number> -f state=closed
ccVersion: 2.1.340
-->
gh api -X PATCH repos/{owner}/{repo}/issues/<number> -f state=closed
