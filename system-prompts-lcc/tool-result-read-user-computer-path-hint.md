<!--
name: 'Tool Result: Read user computer path hint'
description: >-
  Appended hint when a read/search path looks like one on the user's computer,
  naming tools that can reach it
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_READ_USER_COMPUTER_PATH_HINT_VAR_0
  - TOOL_RESULT_READ_USER_COMPUTER_PATH_HINT_VAR_1
  - TOOL_RESULT_READ_USER_COMPUTER_PATH_HINT_VAR_2
  - TOOL_RESULT_READ_USER_COMPUTER_PATH_HINT_VAR_3
  - TOOL_RESULT_READ_USER_COMPUTER_PATH_HINT_VAR_4
-->
 The path you gave starts like one on the user's computer. Neither ${TOOL_RESULT_READ_USER_COMPUTER_PATH_HINT_VAR_0} nor ${TOOL_RESULT_READ_USER_COMPUTER_PATH_HINT_VAR_1} runs there. If this session has ${TOOL_RESULT_READ_USER_COMPUTER_PATH_HINT_VAR_2}, use it to read or search there. In its shell, connected folders are under $HOME/mnt/. Otherwise ${TOOL_RESULT_READ_USER_COMPUTER_PATH_HINT_VAR_3} lists a folder and ${TOOL_RESULT_READ_USER_COMPUTER_PATH_HINT_VAR_4} copies a file here. With none of these tools, tell the user that you cannot reach their computer.
