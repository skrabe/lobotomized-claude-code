<!--
name: 'Tool Result: Built-in gh Run list example'
description: >-
  Instead-of line in the built-in gh refusal for `gh run list`: gh api
  '${}/actions/runs?per_page=20'  # filters: branch=, event=, status=, head_sha=
ccVersion: 2.1.340
-->
gh api 'repos/{owner}/{repo}/actions/runs?per_page=20'  # filters: branch=, event=, status=, head_sha=
