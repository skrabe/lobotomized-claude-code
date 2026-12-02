<!--
name: 'Tool Result: Remote tool answer too large narrower command hint'
description: >-
  Hint appended when a remote machine's tool answer is too large to relay,
  telling Claude to run a narrower command.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_REMOTE_TOOL_ANSWER_TOO_LARGE_NARROWER_COMMAND_HINT_VAR_0
-->
 Run a narrower command instead: read part of the file (offset and limit), ${TOOL_RESULT_REMOTE_TOOL_ANSWER_TOO_LARGE_NARROWER_COMMAND_HINT_VAR_0===""?"filter the output (head, tail, grep), or for an image or screenshot save a smaller copy on the machine and read that.":`or filter the output (head, tail, grep).${TOOL_RESULT_REMOTE_TOOL_ANSWER_TOO_LARGE_NARROWER_COMMAND_HINT_VAR_0}`}
