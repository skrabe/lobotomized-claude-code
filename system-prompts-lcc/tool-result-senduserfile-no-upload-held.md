<!--
name: 'Tool Result: SendUserFile No Upload Held'
description: >-
  SendUserFile error when the session holds no recent upload of the named
  linked-computer files; tells the model to call the upload tool with each ref
  and send again.
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_SENDUSERFILE_NO_UPLOAD_HELD_VAR_0
  - TOOL_RESULT_SENDUSERFILE_NO_UPLOAD_HELD_VAR_1
  - TOOL_RESULT_SENDUSERFILE_NO_UPLOAD_HELD_VAR_2
-->
${TOOL_RESULT_SENDUSERFILE_NO_UPLOAD_HELD_VAR_0} this session has no upload of ${TOOL_RESULT_SENDUSERFILE_NO_UPLOAD_HELD_VAR_1.join(", ")} from the last 45 minutes, so nothing was sent. Call ${TOOL_RESULT_SENDUSERFILE_NO_UPLOAD_HELD_VAR_2.join(" or ")} with each ref named above, then send again after its result comes back. If that send ends like this too, tell the person, and name the files that weren't sent.
