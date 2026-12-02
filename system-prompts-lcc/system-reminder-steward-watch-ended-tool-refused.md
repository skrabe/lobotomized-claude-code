<!--
name: 'System Reminder: Steward watch ended tool refused'
description: >-
  Refuses a tool call after the watch ended and tells Claude to report the pull
  request state
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_0
  - SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_1
  - SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_2
  - SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_3
  - SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_4
  - SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_5
  - SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_6
  - SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_7
  - SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_8
-->
Claude Code did not run this: the watch of ${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_0(SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_1)} has ended${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_2.ranItsDays?` (its ${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_3} days are over)`:""}, so ${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_4?"it arms no more wake-ups":`nothing more runs until the user ${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_5()?SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_6()?"types /steward stop at this session's own prompt, on the computer that runs it, or sends /clear":"types a line at the terminal after this turn ends, or sends /clear":SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_7()?"types a line after this turn ends":`sends ${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_8(SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_1)}`}`}. Change nothing. Tell the user where ${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_1.forge==="git"?"the branch":"the pull request"} stands, ${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_7()?"":SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_5()?SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_6()?"that /steward stop typed at this session's own prompt, on the computer that runs it, or /clear, lifts the watch's limits, ":"that a line typed at the terminal, or /clear, lifts the watch's limits for good, ":`to type ${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_8(SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_1)} or /clear before they go on in this session, `}and that /steward${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_1.forge==="git"?` ${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_1.baseRemote}/${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_1.baseBranch}`:""}${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_7()?" starts a new watch":SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_5()?", typed at the computer, starts a new watch":` then starts a new watch if ${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_1.forge==="git"?"the branch is still there and hasn't landed":"the pull request is still open"}`}.
