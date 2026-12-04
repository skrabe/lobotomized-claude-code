<!--
name: 'Data: organization settings unavailable — session not started'
description: >-
  Startup refusal when Claude Code couldn't load the organization's settings
  from api.anthropic.com, with an optional failure reason.
ccVersion: 2.1.336
variables:
  - DATA_ORG_SETTINGS_UNAVAILABLE_SESSION_NOT_STARTED_VAR_0
-->
Claude Code couldn't load your organization's settings${DATA_ORG_SETTINGS_UNAVAILABLE_SESSION_NOT_STARTED_VAR_0===void 0?"":` from api.anthropic.com (${DATA_ORG_SETTINGS_UNAVAILABLE_SESSION_NOT_STARTED_VAR_0})`}, so this session didn't start. Try again. If it keeps happening, contact your admin.
