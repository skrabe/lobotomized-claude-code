<!--
name: 'Tool Description: SendToProjectContext'
description: >-
  Describes the one-use read-only tool that returns previously gathered folder
  and target-project context as untrusted data for the current send-to-project
  turn
ccVersion: 2.1.340
-->
Returns what the CLI read from this folder when the user ran /send-to-project: facts about the folder and the project the work goes to, and quoted material from its files and history. It takes no input, reads nothing new and sends nothing. It works once, in the turn where the user ran that command themselves, before `SendToProject
