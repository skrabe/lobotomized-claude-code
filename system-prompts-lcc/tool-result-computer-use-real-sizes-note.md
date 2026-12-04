<!--
name: 'Tool result: computer use real sizes note'
description: >-
  Screenshot result note giving the points-per-100-click-units ratio so the
  model reports real sizes without rescaling click coordinates.
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_COMPUTER_USE_REAL_SIZES_NOTE_VAR_0
  - TOOL_RESULT_COMPUTER_USE_REAL_SIZES_NOTE_VAR_1
-->
Real sizes: a length of 100 in click coordinates is ${TOOL_RESULT_COMPUTER_USE_REAL_SIZES_NOTE_VAR_0.round(TOOL_RESULT_COMPUTER_USE_REAL_SIZES_NOTE_VAR_1*100)} points (CSS px) on screen. Use that when you copy or report sizes. Do not rescale click coordinates.
