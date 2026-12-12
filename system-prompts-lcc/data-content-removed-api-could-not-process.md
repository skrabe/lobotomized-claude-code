<!--
name: 'Data: Unprocessable file content placeholder'
description: >-
  Content block replacing a file the API could not process; tells the model not
  to retry and to use a shell command.
ccVersion: 2.1.346
variables:
  - DATA_CONTENT_REMOVED_API_COULD_NOT_PROCESS_VAR_0
  - DATA_CONTENT_REMOVED_API_COULD_NOT_PROCESS_VAR_1
  - DATA_CONTENT_REMOVED_API_COULD_NOT_PROCESS_VAR_2
  - DATA_CONTENT_REMOVED_API_COULD_NOT_PROCESS_VAR_3
  - DATA_CONTENT_REMOVED_API_COULD_NOT_PROCESS_VAR_4
-->
[${DATA_CONTENT_REMOVED_API_COULD_NOT_PROCESS_VAR_0} removed: the API could not process this ${DATA_CONTENT_REMOVED_API_COULD_NOT_PROCESS_VAR_1}${DATA_CONTENT_REMOVED_API_COULD_NOT_PROCESS_VAR_2}. ${DATA_CONTENT_REMOVED_API_COULD_NOT_PROCESS_VAR_4?"Do":"Do"} not retry reading it. ${(DATA_CONTENT_REMOVED_API_COULD_NOT_PROCESS_VAR_1==="image"?DATA_CONTENT_REMOVED_API_COULD_NOT_PROCESS_VAR_3():void 0)??"If you need to inspect it, use a shell command instead."}]
