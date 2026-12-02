<!--
name: 'Tool Result: Artifact type read/write store hint'
description: >-
  Note to read and write an Artifact's store content with read_db/write_db or
  the store tool
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_ARTIFACT_TYPE_READ_STORE_WITH_DB_ACTIONS_VAR_0
  - TOOL_RESULT_ARTIFACT_TYPE_READ_STORE_WITH_DB_ACTIONS_VAR_1
-->
 Where the instructions keep the Artifact's content in its store, read and write it with ${TOOL_RESULT_ARTIFACT_TYPE_READ_STORE_WITH_DB_ACTIONS_VAR_0('action "read_db" and "write_db"',()=>`the ${TOOL_RESULT_ARTIFACT_TYPE_READ_STORE_WITH_DB_ACTIONS_VAR_1} tool`)}.
