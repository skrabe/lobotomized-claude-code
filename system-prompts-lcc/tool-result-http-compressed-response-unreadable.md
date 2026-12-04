<!--
name: HTTP compressed response could not be read
description: >-
  Fetch error when a compressed HTTP response is too large once decompressed or
  fails to decompress, naming the origin and path; reaches the model as a fetch
  tool error.
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_HTTP_COMPRESSED_RESPONSE_UNREADABLE_VAR_0
  - TOOL_RESULT_HTTP_COMPRESSED_RESPONSE_UNREADABLE_VAR_1
-->
the compressed response${TOOL_RESULT_HTTP_COMPRESSED_RESPONSE_UNREADABLE_VAR_0?` from ${TOOL_RESULT_HTTP_COMPRESSED_RESPONSE_UNREADABLE_VAR_0.origin}${TOOL_RESULT_HTTP_COMPRESSED_RESPONSE_UNREADABLE_VAR_0.pathname}`:""} ${TOOL_RESULT_HTTP_COMPRESSED_RESPONSE_UNREADABLE_VAR_1}
