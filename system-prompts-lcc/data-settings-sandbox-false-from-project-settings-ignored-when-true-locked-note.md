<!--
name: >-
  Data: Settings sandbox false from project settings ignored when true locked
  note
description: >-
  Settings-schema describe fragment (Gs): under the po lock condition, and when
  managed, --settings or user settings set true, a false value from project
  settings is ignored while true there still applies.
ccVersion: 2.1.340
-->
When managed settings or a --settings file set allowUnsandboxedCommands: false, or managed settings set network.allowManagedDomainsOnly: true, and managed, --settings or user settings set true, false from project settings (.claude/settings.json and .claude/settings.local.json) is ignored (true there still applies).
