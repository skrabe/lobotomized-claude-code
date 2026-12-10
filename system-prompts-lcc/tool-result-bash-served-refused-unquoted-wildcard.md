<!--
name: 'Tool Result: Served Bash refused unquoted wildcard'
description: >-
  Refusal reason returned to the model when a command contains an unquoted
  wildcard that could expand to option-like filenames, instructing it to quote
  the word.
ccVersion: 2.1.340
-->
gets file names in place of a wildcard, and may read one as an option. Quote the whole word to pass it as written
