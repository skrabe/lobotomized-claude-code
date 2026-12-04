<!--
name: 'System reminder: steward watch ended tool refused'
description: >-
  PreToolUse refusal after the watch ended: tells Claude to change nothing and
  tell the user where things stand and how to lift limits and start a new watch
ccVersion: 2.1.336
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
  - SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_9
  - SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_10
-->
Claude Code did not run this: the watch of ${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_0(SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_1)} has ended${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_2.ranItsDays?` (its ${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_3} days are over)`:""}, so ${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_4?"it arms no more wake-ups":`nothing more runs until the user ${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_5()?SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_6()?"types /steward stop at this session's own prompt, on the computer that runs it, or sends /clear":SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_7(SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_2,SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_8)?"sends a message of their own after this turn ends, at the terminal or from their phone or browser, or sends /clear":"types a line at the terminal after this turn ends, or sends /clear":SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_9()?"types a line after this turn ends":`sends ${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_10(SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_1)}`}`}. Change nothing. Tell the user where ${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_1.forge==="git"?"the branch":"the pull request"} stands, ${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_9()?"":SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_5()?SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_6()?"that /steward stop typed at this session's own prompt, on the computer that runs it, or /clear, lifts the watch's limits, ":SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_7(SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_2,SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_8)?"that their own next message, typed at the terminal or sent from a phone or browser, or /clear, lifts the watch's limits for good, ":"that a line typed at the terminal, or /clear, lifts the watch's limits for good, ":`to type ${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_10(SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_1)} or /clear before they go on in this session, `}and that /steward${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_1.forge==="git"?` ${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_1.baseRemote}/${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_1.baseBranch}`:""}${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_9()?" starts a new watch":SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_5()?", typed at the computer, starts a new watch":` then starts a new watch if ${SYSTEM_REMINDER_STEWARD_WATCH_ENDED_TOOL_REFUSED_VAR_1.forge==="git"?"the branch is still there and hasn't landed":"the pull request is still open"}`}.
