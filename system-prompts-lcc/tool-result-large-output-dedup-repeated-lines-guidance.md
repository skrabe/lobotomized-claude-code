<!--
name: 'Tool Result: Large Output Dedup Repeated Lines Guidance'
description: >-
  Instruction in oversized tool-output notices telling the model to inspect the
  start of the file, deduplicate repeated lines via shell, and note it did so.
ccVersion: 2.1.340
-->
- If a shell tool is available, look at the start of the file first. If it is mostly repeated lines or records, remove the repeats, read what is left and say that you did.
