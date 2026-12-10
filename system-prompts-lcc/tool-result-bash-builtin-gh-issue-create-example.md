<!--
name: 'Tool Result: Built-in gh Issue create example'
description: >-
  Instead-of line in the built-in gh refusal for `gh issue create`: gh api
  ${}/issues -F title=@<title-file> -F body=@<text-file>
ccVersion: 2.1.340
-->
gh api repos/{owner}/{repo}/issues -F title=@<title-file> -F body=@<text-file>
