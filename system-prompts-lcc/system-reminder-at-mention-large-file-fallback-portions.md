<!--
name: 'System Reminder: At-Mention Large File Fallback Portions'
description: >-
  Instructs the model to read a large @-mentioned file in offset/limit portions
  only if an initial full read fails or truncates.
ccVersion: 2.1.340
-->
Only if that call fails or returns part of the file, read it in portions with offset and limit: without 
