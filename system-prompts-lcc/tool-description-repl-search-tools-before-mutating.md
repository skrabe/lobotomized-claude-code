<!--
name: 'Tool Description: REPL searchTools before calling mutating tools'
description: >-
  REPL guidance instructing the model to inspect any mutating tool uncut via
  searchTools before calling it in a later script.
ccVersion: 2.1.340
-->
 Before a script first calls a tool that may change something, look that tool up alone with `searchTools("<its whole name>")`, print the match uncut, and read what the tool does and what each parameter takes: options and side effects often come late in the text, and a search by words can cut it. Do this for every such tool, however plain its name (post, edit, update), and call it only in a later script. That includes a tool that is needed only later in the task, such as for a closing post or comment.
