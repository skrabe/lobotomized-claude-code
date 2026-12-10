<!--
name: 'Tool Result: REPL edit array argument hint'
description: >-
  REPL tool hint instructing the model to join line arrays into a string or use
  literal edit(path, [[old, new], ...]) tuples.
ccVersion: 2.1.340
-->
Hint: join a list of lines into one string, and check that old text read from data is a string. Only edits that the script itself spells out go in as a list: edit(path, [[old, new], …]), then {all} or {soft} if needed.
