<!--
name: 'System Reminder: At-Mention Read Whole File Fallback Clause'
description: >-
  Guidance clause explaining the whole-file Read invocation and fallback to
  partial reads if that call fails or truncates.
ccVersion: 2.1.340
-->
: true and no offset or limit, which returns the whole file. Only if that call fails or returns part of the file, 
