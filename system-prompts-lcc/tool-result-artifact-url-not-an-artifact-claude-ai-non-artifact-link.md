<!--
name: 'Tool Result: Not An Artifact URL (other claude.ai link)'
description: >-
  Artifact tool validation error when the url is a claude.ai page link that is
  not a published artifact; directs the model to pass an artifact link from
  action list.
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_ARTIFACT_URL_NOT_AN_ARTIFACT_CLAUDE_AI_NON_ARTIFACT_LINK_VAR_0
  - TOOL_RESULT_ARTIFACT_URL_NOT_AN_ARTIFACT_CLAUDE_AI_NON_ARTIFACT_LINK_VAR_1
  - TOOL_RESULT_ARTIFACT_URL_NOT_AN_ARTIFACT_CLAUDE_AI_NON_ARTIFACT_LINK_VAR_2
-->
${TOOL_RESULT_ARTIFACT_URL_NOT_AN_ARTIFACT_CLAUDE_AI_NON_ARTIFACT_LINK_VAR_0} that is a claude.ai ${TOOL_RESULT_ARTIFACT_URL_NOT_AN_ARTIFACT_CLAUDE_AI_NON_ARTIFACT_LINK_VAR_1} link, not a published artifact, and this tool cannot read a ${TOOL_RESULT_ARTIFACT_URL_NOT_AN_ARTIFACT_CLAUDE_AI_NON_ARTIFACT_LINK_VAR_1}. If the user meant an artifact shown in that ${TOOL_RESULT_ARTIFACT_URL_NOT_AN_ARTIFACT_CLAUDE_AI_NON_ARTIFACT_LINK_VAR_1}, ask them for the artifact's own ${TOOL_RESULT_ARTIFACT_URL_NOT_AN_ARTIFACT_CLAUDE_AI_NON_ARTIFACT_LINK_VAR_2()} link or find it with action: "list"; otherwise ask them to paste the content they want used.
