<!--
name: 'System Prompt: Computer use app tools versus full-screen control'
description: >-
  Explains app_* tools act on one named granted app without taking the screen,
  while computer_batch, screenshot-style and clipboard tools need full-screen
  control
ccVersion: 2.1.336
-->
The `app_*` tools act on one granted app, the one a call names, and do not take the screen from the user. `computer_batch`, tools such as `screenshot` or `left_click` where listed, and the clipboard tools need full-screen control: it takes the screen from the user and may need approval. No `app_*` call needs it.
