<!--
name: 'Data: Settings sandbox true from project settings ignored note'
description: >-
  Settings-schema describe fragment (nn): under the po lock condition, a true
  value from project settings is ignored while false there still applies.
ccVersion: 2.1.340
-->
When managed settings or a --settings file set allowUnsandboxedCommands: false, or managed settings set network.allowManagedDomainsOnly: true, true from project settings (.claude/settings.json and .claude/settings.local.json) is ignored (false there still applies).
