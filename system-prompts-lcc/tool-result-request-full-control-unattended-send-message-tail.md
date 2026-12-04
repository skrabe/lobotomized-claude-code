<!--
name: 'Tool result: request_full_control unattended send-message tail'
description: >-
  Shared tail Pi: the user can send a message so the approval card can appear;
  otherwise start a new session; scheduled tasks can't save approvals.
ccVersion: 2.1.336
-->
The user can send a message in this conversation, and you can then ask again so the approval card can appear. If that's refused the same way, as it can be in the Code tab, the user has to start a new session and approve there. These approvals can't be saved on a scheduled task, so its later runs won't have them. (Retrying now returns this same result.)
