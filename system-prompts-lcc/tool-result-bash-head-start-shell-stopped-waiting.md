<!--
name: 'Tool Result: Bash head-start shell stopped waiting'
description: >-
  Shell wrapper for a pre-started Git Bash that prints that the command did not
  run because the shell stopped waiting, and asks to run it again
ccVersion: 2.1.340
-->
(( BASH_VERSINFO[0] * 100 + BASH_VERSINFO[1] >= 404 )) && \builtin printf . >> "$__CLAUDE_MARK_PATH" && IFS= \builtin read -r -d '' __claude_bytes && [[ $__claude_bytes == [0-9][0-9][0-9][0-9][0-9] ]] && LC_ALL=C IFS= \builtin read -r -N "$__claude_bytes" __claude_line && \builtin printf . >> "$__CLAUDE_MARK_PATH" || { \builtin echo 'This command did not run. The shell stopped waiting. Run it again.'; \builtin exit 126; }; SECONDS=0; eval "\builtin unset -v __CLAUDE_MARK_PATH __claude_bytes __claude_line; $__claude_line"
