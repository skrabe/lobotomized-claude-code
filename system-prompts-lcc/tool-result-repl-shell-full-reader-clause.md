<!--
name: 'Tool Result: REPL Shell Full Reader Clause'
description: >-
  Tool result clause informing the model that calling a reader synchronously
  after a REPL shell command reads all of its output.
ccVersion: 2.1.340
-->
. A reader called right after $ with no await in between, as in await $`cmd`.text(), reads all of it.
