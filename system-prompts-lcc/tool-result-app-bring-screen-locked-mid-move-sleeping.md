<!--
name: 'Tool Result: App bring screen locked mid-move (sleeping-beauty)'
description: >-
  app_bring_to_current_space result when the screen locked before the move,
  variant with background-screenshot slot.
ccVersion: 2.1.340
-->
The screen locked before the move ran, so the window was not moved. app_screenshot may still work in background mode unless the display is asleep. Try the move again once the user returns and the screen is unlocked. While the screen is locked, do not ask for full-screen control or use the full-screen tools: they cannot unlock it. Go on with other steps that do not need the screen unlocked, and say which step needs it unlocked.
