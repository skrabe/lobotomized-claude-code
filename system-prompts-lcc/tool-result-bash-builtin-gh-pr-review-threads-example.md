<!--
name: 'Tool Result: Built-in gh PR review threads example'
description: >-
  Instead-of line in the built-in gh refusal for `gh pr view` (review threads):
  gh api ${}/pulls/<number>/ccr/review_threads  # its review threads
ccVersion: 2.1.340
-->
gh api repos/{owner}/{repo}/pulls/<number>/ccr/review_threads  # its review threads
