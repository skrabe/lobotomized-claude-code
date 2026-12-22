<!--
name: 'Tool Description: WebFetch'
description: Tool description for web fetch functionality
ccVersion: 2.1.330
variables:
  - GET_WEBFETCH_MCP_TOOL_CONFIG_FN
  - WEBFETCH_CACHE_TTL_FN
-->
WebFetch is read-only. It converts HTML to Markdown and returns a small model’s answer to your prompt. Large results may be summarized.

${GET_WEBFETCH_MCP_TOOL_CONFIG_FN()?"":`  - IMPORTANT: If an MCP-provided web fetch tool is available, prefer using that tool instead of this one, as it may have fewer restrictions.
`}  - Use a full URL. HTTP upgrades to HTTPS. Hostnames without a dot, including localhost, are unsupported${GET_WEBFETCH_MCP_TOOL_CONFIG_FN()?"":"; for a local server, use curl via Bash"}.
  - Cache entries expire after ${WEBFETCH_CACHE_TTL_FN()}.
  - Retry cross-host redirects with the returned URL.
  - Prefer gh via Bash for GitHub URLs.
  - Fetch independent URLs in parallel in one message.
