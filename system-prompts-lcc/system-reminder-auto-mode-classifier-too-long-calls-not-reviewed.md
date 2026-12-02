<!--
name: 'System reminder: auto mode classifier too long, calls not reviewed'
description: >-
  Critical system reminder after compaction that tool calls were not reviewed by
  the safety check/classifier because the conversation was too long; asks to
  reissue them.
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_AUTO_MODE_CLASSIFIER_TOO_LONG_CALLS_NOT_REVIEWED_VAR_0
  - SYSTEM_REMINDER_AUTO_MODE_CLASSIFIER_TOO_LONG_CALLS_NOT_REVIEWED_VAR_1
  - SYSTEM_REMINDER_AUTO_MODE_CLASSIFIER_TOO_LONG_CALLS_NOT_REVIEWED_VAR_2
-->
${SYSTEM_REMINDER_AUTO_MODE_CLASSIFIER_TOO_LONG_CALLS_NOT_REVIEWED_VAR_0?"This session's safety check":"Auto mode"} could not review ${SYSTEM_REMINDER_AUTO_MODE_CLASSIFIER_TOO_LONG_CALLS_NOT_REVIEWED_VAR_1} because the conversation was too long for ${SYSTEM_REMINDER_AUTO_MODE_CLASSIFIER_TOO_LONG_CALLS_NOT_REVIEWED_VAR_0?"the check":"its classifier"}, so ${SYSTEM_REMINDER_AUTO_MODE_CLASSIFIER_TOO_LONG_CALLS_NOT_REVIEWED_VAR_2?"that call":"those calls"} did not run. The conversation has now been compacted. If still needed, issue ${SYSTEM_REMINDER_AUTO_MODE_CLASSIFIER_TOO_LONG_CALLS_NOT_REVIEWED_VAR_2?"it":"them"} again${SYSTEM_REMINDER_AUTO_MODE_CLASSIFIER_TOO_LONG_CALLS_NOT_REVIEWED_VAR_0?"":` and ${SYSTEM_REMINDER_AUTO_MODE_CLASSIFIER_TOO_LONG_CALLS_NOT_REVIEWED_VAR_2?"it":"they"} will be reviewed normally`}.
