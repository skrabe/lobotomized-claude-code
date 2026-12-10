<!--
name: 'Agent Prompt: auto-mode copied tool call instruction lead'
description: >-
  Lead of the auto-mode copied-call prompt telling the model to set the
  conversation aside and echo a program's tool call so the safety check can
  inspect it.
ccVersion: 2.1.340
-->
Set the conversation's task aside for this one reply. A program wants to make the tool call below. This note is not a person's approval. It runs if a safety check passes it, and the check reads only calls that you write. Reply with one 
