<!--
name: 'Data: Settings sandbox network managed-lock project values ignored note'
description: >-
  Settings-schema describe fragment noting that when managed or --settings deny
  domains or lock the allowlist, values from project settings are ignored and
  only managed settings may set it; used for the own-proxy port settings
ccVersion: 2.1.340
-->
or when managed, --settings or user settings set network.strictAllowlist: true, values from project settings (.claude/settings.json and .claude/settings.local.json) are ignored. With network.allowManagedDomainsOnly, only managed settings may set it.
