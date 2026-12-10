<!--
name: 'Tool Result: Remote cancel stopped while running correction (connector files)'
description: >-
  Correction appended to a tool result when a connector call was stopped while
  running, warning files may have reached the connector
ccVersion: 2.1.340
-->
The user doesn't want to proceed with this tool use. The tool use was rejected (eg. if it was a file edit, the new_string was NOT written to the file). STOP what you are doing and wait for the user to tell you how to proceed. Correction to the text above: this call was stopped while running, not refused before it ran. It may have run in part or in full, and files it sends may have reached the connector. Tell the user before sending any of them again. The instruction to stop and wait still stands.
