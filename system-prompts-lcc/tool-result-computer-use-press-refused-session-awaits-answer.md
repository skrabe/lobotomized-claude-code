<!--
name: 'Tool Result: Computer use press refused while session awaits answer'
description: >-
  Explains a click was refused because a Claude Code session is waiting for the
  user's answer in a terminal or editor and asks Claude to have the user answer
  first
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_COMPUTER_USE_PRESS_REFUSED_SESSION_AWAITS_ANSWER_VAR_0
  - TOOL_RESULT_COMPUTER_USE_PRESS_REFUSED_SESSION_AWAITS_ANSWER_VAR_1
-->
${TOOL_RESULT_COMPUTER_USE_PRESS_REFUSED_SESSION_AWAITS_ANSWER_VAR_0?`The Claude Code session "${TOOL_RESULT_COMPUTER_USE_PRESS_REFUSED_SESSION_AWAITS_ANSWER_VAR_0}"`:"A Claude Code session"} on this computer is waiting for the user's answer, and a click in a terminal or editor could give it, so ${TOOL_RESULT_COMPUTER_USE_PRESS_REFUSED_SESSION_AWAITS_ANSWER_VAR_1}. Ask the user to answer it, then try again. Scrolling there and clicks in other apps still work.
