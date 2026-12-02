<!--
name: 'Data: API error, can''t reach API server (FailedToOpenSocket, client cert hint)'
description: >-
  API connection error text for FailedToOpenSocket, with an optional hint that
  CLAUDE_CODE_CLIENT_KEY must match CLAUDE_CODE_CLIENT_CERT
ccVersion: 2.1.334
variables:
  - DATA_API_ERROR_CANNOT_REACH_API_SERVER_CLIENT_CERT_VAR_0
  - DATA_API_ERROR_CANNOT_REACH_API_SERVER_CLIENT_CERT_VAR_1
-->
Can't reach the API server — check your internet or DNS (${DATA_API_ERROR_CANNOT_REACH_API_SERVER_CLIENT_CERT_VAR_0})${DATA_API_ERROR_CANNOT_REACH_API_SERVER_CLIENT_CERT_VAR_1.CLAUDE_CODE_CLIENT_CERT?". If those are fine: CLAUDE_CODE_CLIENT_KEY must match CLAUDE_CODE_CLIENT_CERT, and needs the right passphrase if it's encrypted":""}
