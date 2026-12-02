<!--
name: 'Data: Send to project working tree status'
description: >-
  Reports uncommitted, untracked and unpushed state of the whole repository in
  the send-to-project brief
ccVersion: 2.1.334
variables:
  - DATA_SEND_TO_PROJECT_WORKING_TREE_STATUS_VAR_0
  - DATA_SEND_TO_PROJECT_WORKING_TREE_STATUS_VAR_1
  - DATA_SEND_TO_PROJECT_WORKING_TREE_STATUS_VAR_2
-->
Working tree (whole repository): ${DATA_SEND_TO_PROJECT_WORKING_TREE_STATUS_VAR_0}${DATA_SEND_TO_PROJECT_WORKING_TREE_STATUS_VAR_1.hasUnpushedCommits?DATA_SEND_TO_PROJECT_WORKING_TREE_STATUS_VAR_2:""}.
