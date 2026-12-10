<!--
name: 'Tool Result: Built-in gh Issue edit example'
description: >-
  Instead-of line in the built-in gh refusal for `gh issue edit`: gh api -X
  PATCH ${}/issues/<number> -F title=@<title-file> -F body=@<text-file>
ccVersion: 2.1.340
-->
gh api -X PATCH repos/{owner}/{repo}/issues/<number> -F title=@<title-file> -F body=@<text-file>
