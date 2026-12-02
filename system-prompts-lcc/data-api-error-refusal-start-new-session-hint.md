<!--
name: 'API error: start new session hint'
description: >-
  Hint appended to a repeatedly refused API error message suggesting starting a
  new session (/clear).
ccVersion: 2.1.334
variables:
  - DATA_API_ERROR_REFUSAL_START_NEW_SESSION_HINT_VAR_0
-->
If other sessions work and this one keeps failing, start a new session${DATA_API_ERROR_REFUSAL_START_NEW_SESSION_HINT_VAR_0()?"":" (/clear)"}.
