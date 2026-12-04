<!--
name: 'Tool Result: Workflow script HTML comment opener refused'
description: >-
  Validation error saying a workflow script contains <!-- after its meta
  statement and how to rewrite it
ccVersion: 2.1.336
-->
The script contains `<!--` after its meta statement. Some JavaScript engines read it as the start of a comment and others as code, so this session refuses it there, even inside a string, regular expression, or comment. In a string or regular expression, write it as \x3C!--. In code, put a space after the <. In a comment, remove it.
