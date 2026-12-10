<!--
name: 'Tool Result: REPL auto mode literal-only script requirement clause'
description: >-
  Clause explaining to the model that auto mode inspects REPL scripts before
  execution and requires plain literal tool calls without variables or control
  flow.
ccVersion: 2.1.340
-->
a script that has nothing but tool calls, with every value written out (no variables, `${}`, `+`, loops, functions, comments or \u escapes), because auto mode reads the code before it runs
