<!--
name: 'Tool Result: PowerShell Cloud Command Disallowed Leading Construct'
description: >-
  PowerShell validation error telling the model a cloud command cannot start
  with param(), using, or a named block and to wrap it in a Verb-Noun function.
ccVersion: 2.1.340
-->
A cloud session's PowerShell command can't start with param(), using or a named block such as begin { }. Put that part in a function with a Verb-Noun name.
