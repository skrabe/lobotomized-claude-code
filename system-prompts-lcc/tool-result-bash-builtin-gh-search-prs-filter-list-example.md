<!--
name: 'Tool Result: Built-in gh Search PRs filter-list example'
description: >-
  Instead-of line in the built-in gh refusal for `gh search prs` (proxy refuses
  search): gh api '${}/pulls?state=all&per_page=100'  # ${}: filter a list
ccVersion: 2.1.340
-->
gh api 'repos/{owner}/{repo}/pulls?state=all&per_page=100'  # where this session's GitHub proxy refuses search/: filter a list
