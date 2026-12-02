<!--
name: 'Data: Org hook unconfirmed server admin notice'
description: >-
  Explains an organization's hook did not run because its MCP server could not
  be confirmed as organization-provided
ccVersion: 2.1.334
variables:
  - DATA_ORG_HOOK_UNCONFIRMED_SERVER_ADMIN_NOTICE_VAR_0
  - DATA_ORG_HOOK_UNCONFIRMED_SERVER_ADMIN_NOTICE_VAR_1
-->
Show your administrator this message: your organization's hook did not run, because Claude Code cannot confirm that your organization provided the server '${DATA_ORG_HOOK_UNCONFIRMED_SERVER_ADMIN_NOTICE_VAR_0}' or that it is your own. ${DATA_ORG_HOOK_UNCONFIRMED_SERVER_ADMIN_NOTICE_VAR_1}
