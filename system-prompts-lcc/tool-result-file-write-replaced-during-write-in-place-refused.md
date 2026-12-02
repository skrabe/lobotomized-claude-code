<!--
name: 'Tool Result: in-place write refused, file replaced during write'
description: >-
  Write/edit error when the in-place write cannot confirm the path still leads
  to the opened file (another program may have replaced it)
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_FILE_WRITE_REPLACED_DURING_WRITE_IN_PLACE_REFUSED_VAR_0
-->
Could not rewrite ${TOOL_RESULT_FILE_WRITE_REPLACED_DURING_WRITE_IN_PLACE_REFUSED_VAR_0} in place: could not confirm that this path still leads to the file that was opened. The file was not changed. If another program has this file open, close it and try again. Otherwise, save to another path.
