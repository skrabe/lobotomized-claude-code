<!--
name: 'Tool Result: MCP file input copy into working folder'
description: >-
  Tells Claude a file cannot be attached from its location and to copy it into
  the working folder and retry with the copy's path
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_MCP_FILE_INPUT_COPY_INTO_WORKING_FOLDER_VAR_0
  - TOOL_RESULT_MCP_FILE_INPUT_COPY_INTO_WORKING_FOLDER_VAR_1
  - TOOL_RESULT_MCP_FILE_INPUT_COPY_INTO_WORKING_FOLDER_VAR_2
  - TOOL_RESULT_MCP_FILE_INPUT_COPY_INTO_WORKING_FOLDER_VAR_3
-->
Cannot attach "${TOOL_RESULT_MCP_FILE_INPUT_COPY_INTO_WORKING_FOLDER_VAR_0}": files are not attached straight from ${TOOL_RESULT_MCP_FILE_INPUT_COPY_INTO_WORKING_FOLDER_VAR_1}. If the user's request needs this file, copy it into ${TOOL_RESULT_MCP_FILE_INPUT_COPY_INTO_WORKING_FOLDER_VAR_2} and make the call again with the copy's path. If it is not there or the copy is refused, tell the user. ${TOOL_RESULT_MCP_FILE_INPUT_COPY_INTO_WORKING_FOLDER_VAR_3}
