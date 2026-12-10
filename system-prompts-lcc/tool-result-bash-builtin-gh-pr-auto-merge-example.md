<!--
name: 'Tool Result: Built-in gh PR auto-merge example'
description: >-
  Instead-of line in the built-in gh refusal for `gh pr merge --auto`: gh api -X
  PUT ${}/pulls/<number>/ccr/auto_merge -f merge_method=squash  # --auto; -X
  DELET
ccVersion: 2.1.340
-->
gh api -X PUT repos/{owner}/{repo}/pulls/<number>/ccr/auto_merge -f merge_method=squash  # --auto; -X DELETE cancels it
