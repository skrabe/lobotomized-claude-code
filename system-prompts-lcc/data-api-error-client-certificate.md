<!--
name: 'API error: client certificate'
description: >-
  API error when the server needs a valid client certificate, with
  CLAUDE_CODE_CLIENT_CERT guidance.
ccVersion: 2.1.334
variables:
  - DATA_API_ERROR_CLIENT_CERTIFICATE_VAR_0
  - DATA_API_ERROR_CLIENT_CERTIFICATE_VAR_1
  - DATA_API_ERROR_CLIENT_CERTIFICATE_VAR_2
  - DATA_API_ERROR_CLIENT_CERTIFICATE_VAR_3
-->
${DATA_API_ERROR_CLIENT_CERTIFICATE_VAR_0}: ${DATA_API_ERROR_CLIENT_CERTIFICATE_VAR_1(DATA_API_ERROR_CLIENT_CERTIFICATE_VAR_2)}. ${DATA_API_ERROR_CLIENT_CERTIFICATE_VAR_3.CLAUDE_CODE_CLIENT_CERT?"The server didn't get a valid client certificate. Check that the files in CLAUDE_CODE_CLIENT_CERT and CLAUDE_CODE_CLIENT_KEY exist and the certificate hasn't expired, then try again or start a new session. If that doesn't help, ask your IT team.":"The server needs a valid client certificate, and CLAUDE_CODE_CLIENT_CERT isn't set. If a proxy supplies it, check the proxy. Otherwise, ask your IT team."}
