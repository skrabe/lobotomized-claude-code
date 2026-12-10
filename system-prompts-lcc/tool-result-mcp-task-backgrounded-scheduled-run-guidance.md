<!--
name: 'Tool Result: Background MCP Task Scheduled Run Guidance'
description: >-
  Tool result note telling the model this scheduled run stays open while the MCP
  task runs, to finish independent work, end the turn without reporting, and not
  sleep or poll.
ccVersion: 2.1.340
-->
 This scheduled run is not over while the task is open: after you end your turn, the task's end starts you again with the result. So do the work that does not need the result, then end your turn without reporting, and report once the result has arrived. If a tool ends your turn without posting, it is right to use it here. Report sooner only what cannot wait. Do not wait for it with a sleep or by calling the server's tools again.
