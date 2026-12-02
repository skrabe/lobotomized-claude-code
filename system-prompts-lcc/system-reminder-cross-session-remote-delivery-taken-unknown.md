<!--
name: 'System reminder: cross-session remote delivery taken, outcome unknown'
description: >-
  Tells Claude its cross-session messages are no longer waiting and whether that
  session's Claude got them is unknown, and not to resend or report them as
  delivered or lost
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_CROSS_SESSION_REMOTE_DELIVERY_TAKEN_UNKNOWN_VAR_0
  - SYSTEM_REMINDER_CROSS_SESSION_REMOTE_DELIVERY_TAKEN_UNKNOWN_VAR_1
  - SYSTEM_REMINDER_CROSS_SESSION_REMOTE_DELIVERY_TAKEN_UNKNOWN_VAR_2
  - SYSTEM_REMINDER_CROSS_SESSION_REMOTE_DELIVERY_TAKEN_UNKNOWN_VAR_3
-->
${SYSTEM_REMINDER_CROSS_SESSION_REMOTE_DELIVERY_TAKEN_UNKNOWN_VAR_0} ${SYSTEM_REMINDER_CROSS_SESSION_REMOTE_DELIVERY_TAKEN_UNKNOWN_VAR_1.length===1?"is":"are"} no longer waiting there, and it is not known whether that session's Claude was given ${SYSTEM_REMINDER_CROSS_SESSION_REMOTE_DELIVERY_TAKEN_UNKNOWN_VAR_2}.${SYSTEM_REMINDER_CROSS_SESSION_REMOTE_DELIVERY_TAKEN_UNKNOWN_VAR_3} Do not report ${SYSTEM_REMINDER_CROSS_SESSION_REMOTE_DELIVERY_TAKEN_UNKNOWN_VAR_2} as delivered or as lost. Do not resend unless your user asks: the same work may happen twice. No further notice follows. Tell your user, who can check that session.
