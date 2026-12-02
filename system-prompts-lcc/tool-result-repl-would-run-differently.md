<!--
name: 'Tool Result: REPL would run script differently'
description: >-
  REPL script-check refusal for constructs (__dirname, export, switch-case
  functions, leading {) REPL would run differently
ccVersion: 2.1.334
-->
REPL would have run it differently from how it is written. That happens, for example, with __dirname, __filename, module.require, export, a function declared in a switch case, and a script that starts with { and is not one object. Write that part another way.
