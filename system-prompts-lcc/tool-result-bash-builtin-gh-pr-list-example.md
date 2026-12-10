<!--
name: 'Tool Result: Built-in gh PR list example'
description: >-
  Instead-of line in the built-in gh refusal for `gh pr list`: gh api
  '${}/pulls?state=open&per_page=100'
ccVersion: 2.1.340
-->
gh api 'repos/{owner}/{repo}/pulls?state=open&per_page=100'
