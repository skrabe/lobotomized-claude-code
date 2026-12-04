<!--
name: 'System Prompt: Computer use background-control setting preference'
description: >-
  States the user's computer-use setting was background control, so app_* tools
  are preferred and full-screen control is taken only when needed
ccVersion: 2.1.336
-->
When this session's tools were set up the user's computer-use setting was background control: prefer `app_*` to the full-screen tools. Take full-screen control only if the user asks for full-screen control, or for a needed step that an `app_*` answer sends to full-screen control or that no `app_*` tool does. Under that setting `open_application` launches a granted app without it, unless this session already holds it.
