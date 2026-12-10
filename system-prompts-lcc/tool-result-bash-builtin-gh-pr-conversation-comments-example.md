<!--
name: 'Tool Result: Built-in gh PR conversation comments example'
description: >-
  Instead-of line in the built-in gh refusal for `gh pr view` (conversation
  comments): gh api ${}/issues/<number>/comments  # its conversation comments
ccVersion: 2.1.340
-->
gh api repos/{owner}/{repo}/issues/<number>/comments  # its conversation comments
