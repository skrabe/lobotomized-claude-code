<!--
name: 'Data: Artifact auto-reply typed-input receipt clause'
description: >-
  Receipt clause explaining that on hosts passing typed input through, the
  user’s next typed message (or a typed /command in the same turn) resumes the
  paused artifact auto-reply, as does a publish the user asks for
ccVersion: 2.1.336
variables:
  - DATA_TASK_NOTIFICATION_ARTIFACT_AUTO_REPLY_TYPED_INPUT_RECEIPT_VAR_0
  - DATA_TASK_NOTIFICATION_ARTIFACT_AUTO_REPLY_TYPED_INPUT_RECEIPT_VAR_1
  - DATA_TASK_NOTIFICATION_ARTIFACT_AUTO_REPLY_TYPED_INPUT_RECEIPT_VAR_2
  - DATA_TASK_NOTIFICATION_ARTIFACT_AUTO_REPLY_TYPED_INPUT_RECEIPT_VAR_3
  - DATA_TASK_NOTIFICATION_ARTIFACT_AUTO_REPLY_TYPED_INPUT_RECEIPT_VAR_4
  - DATA_TASK_NOTIFICATION_ARTIFACT_AUTO_REPLY_TYPED_INPUT_RECEIPT_VAR_5
  - DATA_TASK_NOTIFICATION_ARTIFACT_AUTO_REPLY_TYPED_INPUT_RECEIPT_VAR_6
-->
on hosts that pass typed input through as the user's, the user's next typed message resumes ${DATA_TASK_NOTIFICATION_ARTIFACT_AUTO_REPLY_TYPED_INPUT_RECEIPT_VAR_0} (the lines above this notice tell you whether that has already happened: if they say this notice came "${DATA_TASK_NOTIFICATION_ARTIFACT_AUTO_REPLY_TYPED_INPUT_RECEIPT_VAR_1}", that message has already resumed ${DATA_TASK_NOTIFICATION_ARTIFACT_AUTO_REPLY_TYPED_INPUT_RECEIPT_VAR_0}; if they say "${DATA_TASK_NOTIFICATION_ARTIFACT_AUTO_REPLY_TYPED_INPUT_RECEIPT_VAR_2}", the pause still holds unless this same turn carries a /command the user typed themselves and sent to you as a request, with the command's instructions after it (not one recorded as run directly in Claude Code, such as /model, and not a scheduled or /loop wake-up), which has already resumed ${DATA_TASK_NOTIFICATION_ARTIFACT_AUTO_REPLY_TYPED_INPUT_RECEIPT_VAR_0}), as does a publish of ${DATA_TASK_NOTIFICATION_ARTIFACT_AUTO_REPLY_TYPED_INPUT_RECEIPT_VAR_3} the user asks for${DATA_TASK_NOTIFICATION_ARTIFACT_AUTO_REPLY_TYPED_INPUT_RECEIPT_VAR_4}${DATA_TASK_NOTIFICATION_ARTIFACT_AUTO_REPLY_TYPED_INPUT_RECEIPT_VAR_5}; ${DATA_TASK_NOTIFICATION_ARTIFACT_AUTO_REPLY_TYPED_INPUT_RECEIPT_VAR_6}
