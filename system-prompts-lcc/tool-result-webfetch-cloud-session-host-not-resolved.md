<!--
name: 'Tool result: WebFetch cloud host not resolved'
description: WebFetch error in cloud sessions when a host fails to resolve.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_WEBFETCH_CLOUD_SESSION_HOST_NOT_RESOLVED_VAR_0
  - TOOL_RESULT_WEBFETCH_CLOUD_SESSION_HOST_NOT_RESOLVED_VAR_1
  - TOOL_RESULT_WEBFETCH_CLOUD_SESSION_HOST_NOT_RESOLVED_VAR_2
-->
${TOOL_RESULT_WEBFETCH_CLOUD_SESSION_HOST_NOT_RESOLVED_VAR_0}. In this cloud session a host fails to resolve like this when it is outside the session's allowed network domains, or does not exist. If another host has failed the same way, stop trying more sites: carry on without them, and say in your answer that ${new TOOL_RESULT_WEBFETCH_CLOUD_SESSION_HOST_NOT_RESOLVED_VAR_1(TOOL_RESULT_WEBFETCH_CLOUD_SESSION_HOST_NOT_RESOLVED_VAR_2).hostname} has to be allowed in the session's network settings. Fetch it again only once the user says it is allowed.
