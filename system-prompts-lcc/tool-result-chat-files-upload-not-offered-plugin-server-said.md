<!--
name: 'Tool result: chat files not offered by plugin server'
description: >-
  Per-file upload failure quoting the plugin server's reason and telling Claude
  to inform the person if nothing can be done
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_CHAT_FILES_UPLOAD_NOT_OFFERED_PLUGIN_SERVER_SAID_VAR_0
  - TOOL_RESULT_CHAT_FILES_UPLOAD_NOT_OFFERED_PLUGIN_SERVER_SAID_VAR_1
-->
not uploaded: ${TOOL_RESULT_CHAT_FILES_UPLOAD_NOT_OFFERED_PLUGIN_SERVER_SAID_VAR_0.ref}. The plugin's server said: ${TOOL_RESULT_CHAT_FILES_UPLOAD_NOT_OFFERED_PLUGIN_SERVER_SAID_VAR_1(TOOL_RESULT_CHAT_FILES_UPLOAD_NOT_OFFERED_PLUGIN_SERVER_SAID_VAR_0.said)} If nothing there can be done, tell the person.
