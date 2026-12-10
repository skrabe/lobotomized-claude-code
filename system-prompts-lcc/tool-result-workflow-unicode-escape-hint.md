<!--
name: 'Tool Result: workflow script \u escape rejection hint'
description: >-
  Tool-result hint telling the model that \u escapes inside workflow script code
  decode back to the disallowed character and to use args instead.
ccVersion: 2.1.340
-->
A \u escape won't help here, because this call came from code and a single escape turns back into the same character. Remove the characters, or pass the text in the args input.
