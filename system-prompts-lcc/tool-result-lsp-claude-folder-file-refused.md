<!--
name: 'Tool Result: LSP refuses Claude''s own folders'
description: >-
  Tells Claude language servers do not open files in Claude's own folders such
  as the scratchpad, so it should read the file instead
ccVersion: 2.1.334
-->
Language servers don't open files in Claude's own folders, such as the scratchpad, because they can run what is saved there. Read the file instead. Retrying won't help.
