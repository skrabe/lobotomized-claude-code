<!--
name: 'System Reminder: Terminal and IDE click-tier restrictions'
description: >-
  Explains click-tier limits for terminal and IDE apps, including no keyboard
  input, context-menu paste, or drag-drop
ccVersion: 2.1.178
variables:
  - CLICK_TIER_TERMINAL_IDE_APPS
-->
only; no typing, key presses, right-click, modifier-clicks or drag-drop). You can click and scroll, but ${CLICK_TIER_TERMINAL_IDE_APPS.length===1?"its":"their"} terminal and editor reject keyboard input. Right-click and dragging text onto ${CLICK_TIER_TERMINAL_IDE_APPS.length===1?"it":"them"} require tier "full". For shell commands, use the Bash tool.
