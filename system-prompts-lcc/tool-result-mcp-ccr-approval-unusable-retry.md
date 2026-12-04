<!--
name: 'Tool Result: MCP CCR approval could not be used'
description: >-
  MCP tool error when a held approval could not be used: the call did not run
  this time, so check for an earlier run before calling again for a new approval
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_MCP_CCR_APPROVAL_UNUSABLE_RETRY_VAR_0
-->
MCP tool call requires approval. ${TOOL_RESULT_MCP_CCR_APPROVAL_UNUSABLE_RETRY_VAR_0} was refused: its approval could not be used. The call was not run this time, but an earlier try may have run it. If running it twice could do harm, first find out whether it has already run, and tell the user if you can't. Then call ${TOOL_RESULT_MCP_CCR_APPROVAL_UNUSABLE_RETRY_VAR_0} again to ask for a new approval.
