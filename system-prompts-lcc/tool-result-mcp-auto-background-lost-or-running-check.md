<!--
name: 'Tool Result: Auto-Backgrounded MCP Call Lost or Running Check'
description: >-
  Tool result note telling the model that if a later message arrives without the
  result, the call may still be running or lost so check before repeating it or
  stop it with TaskStop.
ccVersion: 2.1.340
-->
 If a later message comes and the result has not, the call may still be running or may be lost: check whether it did its work before you make it again. To stop it, use 
