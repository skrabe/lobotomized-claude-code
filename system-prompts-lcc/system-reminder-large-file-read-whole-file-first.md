<!--
name: 'System Reminder: Large file read whole file first'
description: >-
  Instruction telling the model to read the whole file without offset or limit
  first and fall back to chunked reading only if that fails or returns a partial
  result.
ccVersion: 2.1.340
-->
: true and no offset or limit, which returns the whole file. Only if that call fails or returns part of the file:
