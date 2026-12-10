<!--
name: 'Tool Result: Built-in gh Search issues filter-list example'
description: >-
  Instead-of line in the built-in gh refusal for `gh search issues` (proxy
  refuses search): gh api '${}/issues?state=all&labels=<label>'  # ${}: filter a
  list
ccVersion: 2.1.340
-->
gh api 'repos/{owner}/{repo}/issues?state=all&labels=<label>'  # where this session's GitHub proxy refuses search/: filter a list
