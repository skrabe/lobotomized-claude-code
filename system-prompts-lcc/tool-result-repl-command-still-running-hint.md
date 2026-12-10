<!--
name: 'Tool Result: REPL output accessor called on running command hint'
description: >-
  REPL tool error hint telling the model that text()/lines()/json() require an
  exited command and .running exposes task and file.
ccVersion: 2.1.340
-->
(text(), lines() and json() read the output of a command that has exited. This one has not, so there is none yet: .running on the awaited $ names the task and the file)
