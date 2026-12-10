<!--
name: 'Tool Result: Built-in gh PR edit example'
description: >-
  Instead-of line in the built-in gh refusal for `gh pr edit`: gh api -X PATCH
  ${}/pulls/<number> -F title=@<title-file> -F body=@<text-file>
ccVersion: 2.1.340
-->
gh api -X PATCH repos/{owner}/{repo}/pulls/<number> -F title=@<title-file> -F body=@<text-file>
