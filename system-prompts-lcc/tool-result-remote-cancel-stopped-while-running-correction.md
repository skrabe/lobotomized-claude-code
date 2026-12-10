<!--
name: 'Tool Result: Remote cancel stopped while running correction'
description: >-
  Tool result appended to the rejection text when a remote cancel stopped a call
  mid-run, correcting that the call may have partly or fully run and that
  started work may still be running.
ccVersion: 2.1.340
-->
The user doesn't want to proceed with this tool use. The tool use was rejected (eg. if it was a file edit, the new_string was NOT written to the file). STOP what you are doing and wait for the user to tell you how to proceed. Correction to the text above: this call was stopped while running, not refused before it ran. It may have run in part or in full, and its changes may have been written. No permission prompt was involved. Work it started elsewhere (a remote command, a background process) may still be running, so check before starting the same work again. The instruction to stop and wait still stands.
