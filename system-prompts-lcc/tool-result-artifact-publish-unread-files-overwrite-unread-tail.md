<!--
name: 'Tool Result: Artifact publish unread files overwrite_unread tail'
description: >-
  Tells Claude to name the unread paths in overwrite_unread, warning that a
  concurrent change makes the publish fail
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_ARTIFACT_PUBLISH_UNREAD_FILES_OVERWRITE_UNREAD_TAIL_VAR_0
  - TOOL_RESULT_ARTIFACT_PUBLISH_UNREAD_FILES_OVERWRITE_UNREAD_TAIL_VAR_1
  - TOOL_RESULT_ARTIFACT_PUBLISH_UNREAD_FILES_OVERWRITE_UNREAD_TAIL_VAR_2
-->
${TOOL_RESULT_ARTIFACT_PUBLISH_UNREAD_FILES_OVERWRITE_UNREAD_TAIL_VAR_0} ${TOOL_RESULT_ARTIFACT_PUBLISH_UNREAD_FILES_OVERWRITE_UNREAD_TAIL_VAR_1} and name ${TOOL_RESULT_ARTIFACT_PUBLISH_UNREAD_FILES_OVERWRITE_UNREAD_TAIL_VAR_2?"that path":"those paths"} in \`overwrite_unread\`; if anyone has changed a file that publish writes or removes in the meantime, nothing is published and you will be told.
