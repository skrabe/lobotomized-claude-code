<!--
name: 'Tool Result: in-place write refused, new file content preserved'
description: >-
  Write error when the path no longer leads to a file this save had just
  created: an empty file may remain and the new content was preserved at another
  path
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_FILE_WRITE_IN_PLACE_PATH_UNCONFIRMED_NEW_FILE_PRESERVED_VAR_0
  - TOOL_RESULT_FILE_WRITE_IN_PLACE_PATH_UNCONFIRMED_NEW_FILE_PRESERVED_VAR_1
-->
Could not rewrite ${TOOL_RESULT_FILE_WRITE_IN_PLACE_PATH_UNCONFIRMED_NEW_FILE_PRESERVED_VAR_0} in place: could not confirm that this path still leads to the file that was opened. This save had just created that file, so an empty file may now be there. The new content was preserved at ${TOOL_RESULT_FILE_WRITE_IN_PLACE_PATH_UNCONFIRMED_NEW_FILE_PRESERVED_VAR_1}. Save it to another path.
