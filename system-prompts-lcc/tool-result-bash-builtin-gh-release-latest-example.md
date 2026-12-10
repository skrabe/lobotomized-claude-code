<!--
name: 'Tool Result: Built-in gh Release latest example'
description: >-
  Instead-of line in the built-in gh refusal for `gh release view` (latest): gh
  api ${}/releases/latest  # the latest release
ccVersion: 2.1.340
-->
gh api repos/{owner}/{repo}/releases/latest  # the latest release
