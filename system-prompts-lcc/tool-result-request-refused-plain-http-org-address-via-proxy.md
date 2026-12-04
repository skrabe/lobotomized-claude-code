<!--
name: 'Tool Result: Request refused for plain http organization address via proxy'
description: >-
  Explains Claude Code did not send a request to an admin-console plain http
  local address because it would cross the network proxy unencrypted, and how to
  add it to no_proxy
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_REQUEST_REFUSED_PLAIN_HTTP_ORG_ADDRESS_VIA_PROXY_VAR_0
  - TOOL_RESULT_REQUEST_REFUSED_PLAIN_HTTP_ORG_ADDRESS_VIA_PROXY_VAR_1
-->
Claude Code did not send this request. It was for a plain http address on this computer, which your organization set in the admin console, and it would go through your network proxy unencrypted. Add ${TOOL_RESULT_REQUEST_REFUSED_PLAIN_HTTP_ORG_ADDRESS_VIA_PROXY_VAR_0.hostname}:${TOOL_RESULT_REQUEST_REFUSED_PLAIN_HTTP_ORG_ADDRESS_VIA_PROXY_VAR_0.port||80} to ${TOOL_RESULT_REQUEST_REFUSED_PLAIN_HTTP_ORG_ADDRESS_VIA_PROXY_VAR_1}, then start Claude Code again.
