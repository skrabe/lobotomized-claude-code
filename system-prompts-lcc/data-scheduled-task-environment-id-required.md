<!--
name: 'Data: Scheduled task environment id required'
description: >-
  Says every scheduled task needs an environment_id and to ask the user which
  environment to use
ccVersion: 2.1.336
variables:
  - DATA_SCHEDULED_TASK_ENVIRONMENT_ID_REQUIRED_VAR_0
-->
Every scheduled task requires an \`environment_id\` in the job config. This determines where the cloud agent runs. Ask the user which environment to use.

${DATA_SCHEDULED_TASK_ENVIRONMENT_ID_REQUIRED_VAR_0}

Use the \`id\` value as the \`environment_id\` in \`job_config.ccr.environment_id\`.
