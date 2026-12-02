<!--
name: 'Tool Result: Artifact auto mode unreadable path refused'
description: >-
  Validation error when auto mode's check may not see which file file_path
  names.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_ARTIFACT_AUTO_MODE_UNREADABLE_PATH_REFUSED_VAR_0
  - TOOL_RESULT_ARTIFACT_AUTO_MODE_UNREADABLE_PATH_REFUSED_VAR_1
  - TOOL_RESULT_ARTIFACT_AUTO_MODE_UNREADABLE_PATH_REFUSED_VAR_2
  - TOOL_RESULT_ARTIFACT_AUTO_MODE_UNREADABLE_PATH_REFUSED_VAR_3
-->
Nothing was sent: auto mode's check may not see which file \`file_path\` names, because it has a ".." part, a control character, a line break or a blank at either end, is longer than ${TOOL_RESULT_ARTIFACT_AUTO_MODE_UNREADABLE_PATH_REFUSED_VAR_0} bytes or, on Windows, has no drive letter. ${TOOL_RESULT_ARTIFACT_AUTO_MODE_UNREADABLE_PATH_REFUSED_VAR_1(TOOL_RESULT_ARTIFACT_AUTO_MODE_UNREADABLE_PATH_REFUSED_VAR_2)?"No spelling of this path works, so move or rename the file to a short, plain path.":`Pass the resolved path instead: ${TOOL_RESULT_ARTIFACT_AUTO_MODE_UNREADABLE_PATH_REFUSED_VAR_3(TOOL_RESULT_ARTIFACT_AUTO_MODE_UNREADABLE_PATH_REFUSED_VAR_2)}`}
