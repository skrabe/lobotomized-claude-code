<!--
name: 'Bash find/grep: skipped ~/Library data'
description: >-
  stderr printed by the shell-snapshot find/grep wrapper when a recursive search
  skips ~/Library data from other apps; tells how to search one.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_BASH_FIND_GREP_SKIPS_LIBRARY_DATA_VAR_0
  - TOOL_RESULT_BASH_FIND_GREP_SKIPS_LIBRARY_DATA_VAR_1
  - TOOL_RESULT_BASH_FIND_GREP_SKIPS_LIBRARY_DATA_VAR_2
-->
${TOOL_RESULT_BASH_FIND_GREP_SKIPS_LIBRARY_DATA_VAR_0}: skips ${TOOL_RESULT_BASH_FIND_GREP_SKIPS_LIBRARY_DATA_VAR_1.map((TOOL_RESULT_BASH_FIND_GREP_SKIPS_LIBRARY_DATA_VAR_2)=>`~/Library/${TOOL_RESULT_BASH_FIND_GREP_SKIPS_LIBRARY_DATA_VAR_2}`).join(" and ")} (data from other apps). To search one, give its path.
