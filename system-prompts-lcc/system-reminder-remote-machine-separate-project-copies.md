<!--
name: 'System Reminder: Remote machine separate project copies'
description: >-
  Tells the session that its own checkout is the primary copy and the folder on
  the user's machine is a separate unsynced copy that may sit at another commit,
  hold uncommitted work, or not even be the same repository, and to state which
  copy any report refers to
ccVersion: 2.1.317
variables:
  - REMOTE_MACHINE_NAME
-->
- Work in this session’s copy. The folder on ${REMOTE_MACHINE_NAME} may be a different repo or contain other changes. Tools on ${REMOTE_MACHINE_NAME} affect only that copy. Nothing syncs automatically. Say which copy you read or changed.
