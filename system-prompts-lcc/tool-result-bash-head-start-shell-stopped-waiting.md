<!--
name: 'Tool Result: Bash head-start shell stopped waiting'
description: >-
  Shell wrapper for a pre-started Git Bash that prints that the command did not
  run because the shell stopped waiting, and asks to run it again
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_BASH_HEAD_START_SHELL_STOPPED_WAITING_VAR_0
  - TOOL_RESULT_BASH_HEAD_START_SHELL_STOPPED_WAITING_VAR_1
-->
(( BASH_VERSINFO[0] * 100 + BASH_VERSINFO[1] >= 404 )) && \\builtin printf . >> "$${TOOL_RESULT_BASH_HEAD_START_SHELL_STOPPED_WAITING_VAR_0}" && IFS= \\builtin read -r -d '' __claude_bytes && [[ $__claude_bytes == [0-9][0-9][0-9][0-9][0-9] ]] && LC_ALL=C IFS= \\builtin read -r -N "$__claude_bytes" __claude_line && \\builtin printf . >> "$${TOOL_RESULT_BASH_HEAD_START_SHELL_STOPPED_WAITING_VAR_0}" || { \\builtin echo 'This command did not run. The shell stopped waiting. Run it again.'; \\builtin exit ${TOOL_RESULT_BASH_HEAD_START_SHELL_STOPPED_WAITING_VAR_1}; }; SECONDS=0; eval "\\builtin unset -v ${TOOL_RESULT_BASH_HEAD_START_SHELL_STOPPED_WAITING_VAR_0} __claude_bytes __claude_line; $__claude_line"
