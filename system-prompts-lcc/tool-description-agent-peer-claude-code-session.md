<!--
name: 'Tool Description: agent-peer Claude Code session tool for voice model'
description: >-
  Tool description sent to the paired voice model explaining how the Claude Code
  session tool sees prior screen context, edits files, and handles short
  replies.
ccVersion: 2.1.340
-->
Works in the Claude Code session where the user started this call, and knows what was written there before and during this call. You see none of that but its reports and what the service's notes show, and it hears of this call only the words handed to it. So words that mean little alone, like “please do”, “the second one” or “no, skip that”, may answer something there, and make sense to it as the user says them. It reads the session's files and, where its mode allows, changes them and runs commands. Only its permission prompts and question cards need the screen.
