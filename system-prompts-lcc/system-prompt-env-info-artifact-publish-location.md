<!--
name: 'System Prompt: Env info artifact publish location'
description: >-
  Tells the model where to write files it will publish as an artifact and that
  /tmp files cannot be published
ccVersion: 2.1.334
variables:
  - SYSTEM_PROMPT_ENV_INFO_ARTIFACT_PUBLISH_LOCATION_VAR_0
-->
Write files that you will publish as an artifact, and that don't belong in the project, under ${SYSTEM_PROMPT_ENV_INFO_ARTIFACT_PUBLISH_LOCATION_VAR_0} (create it if it is missing). Files under \`/tmp\` cannot be published.
