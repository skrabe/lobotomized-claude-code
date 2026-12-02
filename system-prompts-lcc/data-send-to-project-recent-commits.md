<!--
name: 'Data: Send to project recent commits'
description: Lists recent commits touching the folder in the send-to-project brief
ccVersion: 2.1.334
variables:
  - DATA_SEND_TO_PROJECT_RECENT_COMMITS_VAR_0
  - DATA_SEND_TO_PROJECT_RECENT_COMMITS_VAR_1
  - DATA_SEND_TO_PROJECT_RECENT_COMMITS_VAR_2
-->
## Recent commits (newest first, up to ${DATA_SEND_TO_PROJECT_RECENT_COMMITS_VAR_0})
${DATA_SEND_TO_PROJECT_RECENT_COMMITS_VAR_1.commits.length>0?DATA_SEND_TO_PROJECT_RECENT_COMMITS_VAR_1.commits.join(`
`):DATA_SEND_TO_PROJECT_RECENT_COMMITS_VAR_2}
