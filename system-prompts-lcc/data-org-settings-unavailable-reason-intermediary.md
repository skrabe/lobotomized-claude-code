<!--
name: 'Data: organization settings unavailable — intermediary reason'
description: >-
  Parenthetical reason slot saying an unexpected reply came, maybe from a proxy
  or firewall, with optional HTTP status.
ccVersion: 2.1.336
variables:
  - DATA_ORG_SETTINGS_UNAVAILABLE_REASON_INTERMEDIARY_VAR_0
-->
unexpected reply, maybe from a proxy or firewall${DATA_ORG_SETTINGS_UNAVAILABLE_REASON_INTERMEDIARY_VAR_0===void 0?"":`, HTTP ${DATA_ORG_SETTINGS_UNAVAILABLE_REASON_INTERMEDIARY_VAR_0}`}
