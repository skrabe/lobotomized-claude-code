<!--
name: 'Tool Result: Built-in gh PR ready for review example'
description: >-
  Instead-of line in the built-in gh refusal for `gh pr ready`: gh api -X POST
  ${}/pulls/<number>/ccr/ready_for_review
ccVersion: 2.1.340
-->
gh api -X POST repos/{owner}/{repo}/pulls/<number>/ccr/ready_for_review
