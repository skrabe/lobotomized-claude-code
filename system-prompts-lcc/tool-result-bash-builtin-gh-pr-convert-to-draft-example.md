<!--
name: 'Tool Result: Built-in gh PR convert to draft example'
description: >-
  Instead-of line in the built-in gh refusal for `gh pr ready --undo`: gh api -X
  POST ${}/pulls/<number>/ccr/convert_to_draft  # --undo
ccVersion: 2.1.340
-->
gh api -X POST repos/{owner}/{repo}/pulls/<number>/ccr/convert_to_draft  # --undo
