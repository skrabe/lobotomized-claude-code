<!--
name: 'Notification: Attachment left in place uncompared'
description: >-
  Tells Claude an attached file was not written because a file already stood at
  the path, uncompared with the upload
ccVersion: 2.1.336
variables:
  - NOTIFICATION_ATTACHMENT_LEFT_IN_PLACE_UNCOMPARED_VAR_0
-->
A file attached to a user message was not written to "${NOTIFICATION_ATTACHMENT_LEFT_IN_PLACE_UNCOMPARED_VAR_0}", where a file already stood. That file was left in place and was not compared with the upload: it may be the same file, or a copy changed during this session
