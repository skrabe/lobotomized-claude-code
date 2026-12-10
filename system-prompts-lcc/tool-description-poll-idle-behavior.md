<!--
name: 'Tool Description: Poll idle behavior'
description: >-
  Explains that calling Poll with nothing else to do signals idleness, returns
  pending events immediately, and otherwise waits.
ccVersion: 2.1.340
-->
Calling this tool with nothing else to do signals that you are idle. If events are pending, they are returned immediately as this call's result. Otherwise the call waits until something arrives: a delivered event returns as the result, and new user input usually returns the literal result "(no pending events)" so the turn can end and the input can be processed. "(no pending events)" means only that this call delivered no event. Something may still be queued that this tool never delivers, for example a scheduled prompt or a message held for the end of your turn: it reaches you only after you end your turn.
