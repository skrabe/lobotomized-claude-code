<!--
name: 'Tool Result: Built-in gh Commit check runs example'
description: >-
  Instead-of line in the built-in gh refusal for `gh pr checks` / `gh run`: gh
  api ${}/commits/<sha>/check-runs
ccVersion: 2.1.340
-->
gh api repos/{owner}/{repo}/commits/<sha>/check-runs
