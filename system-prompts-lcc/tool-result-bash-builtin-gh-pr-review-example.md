<!--
name: 'Tool Result: Built-in gh PR review example'
description: >-
  Instead-of line in the built-in gh refusal for `gh pr review`: gh api
  ${}/pulls/<number>/reviews -f event=COMMENT -F body=@<text-file>  # or
  event=REQUEST_CHANGES
ccVersion: 2.1.340
-->
gh api repos/{owner}/{repo}/pulls/<number>/reviews -f event=COMMENT -F body=@<text-file>  # or event=REQUEST_CHANGES
