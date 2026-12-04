<!--
name: 'Data: background session — trust file unreadable'
description: >-
  Refusal to start a background session because the config file holding
  workspace trust could not be read at startup.
ccVersion: 2.1.336
variables:
  - DATA_BG_SESSION_TRUST_FILE_UNREADABLE_VAR_0
  - DATA_BG_SESSION_TRUST_FILE_UNREADABLE_VAR_1
  - DATA_BG_SESSION_TRUST_FILE_UNREADABLE_VAR_2
-->
Can't start a background session: ${DATA_BG_SESSION_TRUST_FILE_UNREADABLE_VAR_0(DATA_BG_SESSION_TRUST_FILE_UNREADABLE_VAR_1())} couldn't be read when this run started, so trust in ${DATA_BG_SESSION_TRUST_FILE_UNREADABLE_VAR_2} isn't saved. Make the file readable, start Claude Code again, then retry.
