<!--
name: 'Tool Result: MCP file input refused for external invitee'
description: >-
  Tells Claude an Artifact refuses this file from an invitee of another
  organization, allows one re-encoded copy, then says to tell the user
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_MCP_FILE_INPUT_ARTIFACT_REFUSED_EXTERNAL_INVITEE_VAR_0
  - TOOL_RESULT_MCP_FILE_INPUT_ARTIFACT_REFUSED_EXTERNAL_INVITEE_VAR_1
-->
Cannot attach "${TOOL_RESULT_MCP_FILE_INPUT_ARTIFACT_REFUSED_EXTERNAL_INVITEE_VAR_0}": Artifacts does not accept this file from someone invited from another organization, and it will refuse the same file every time. ${TOOL_RESULT_MCP_FILE_INPUT_ARTIFACT_REFUSED_EXTERNAL_INVITEE_VAR_1} Do not send this file again. If it is an image, a video or a text file, you may try one new copy: PNG, JPEG or MP4, or UTF-8 for text. If that is refused too, or it is another kind of file, tell the user that it was refused, and that a member of the organization that owns the artifact may be able to add it.
