<!--
name: 'Tool Result: Artifact own files unlistable, type shown'
description: >-
  Explains this session can't list the Artifact's own files, shows its type
  instead, and warns not to treat it as empty
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_ARTIFACT_INSTANCE_FILES_UNLISTABLE_TYPE_SHOWN_VAR_0
  - TOOL_RESULT_ARTIFACT_INSTANCE_FILES_UNLISTABLE_TYPE_SHOWN_VAR_1
  - TOOL_RESULT_ARTIFACT_INSTANCE_FILES_UNLISTABLE_TYPE_SHOWN_VAR_2
  - TOOL_RESULT_ARTIFACT_INSTANCE_FILES_UNLISTABLE_TYPE_SHOWN_VAR_3
  - TOOL_RESULT_ARTIFACT_INSTANCE_FILES_UNLISTABLE_TYPE_SHOWN_VAR_4
-->
This session can't list or read this Artifact's own published files, and retrying won't help. It was made from the ${TOOL_RESULT_ARTIFACT_INSTANCE_FILES_UNLISTABLE_TYPE_SHOWN_VAR_0(TOOL_RESULT_ARTIFACT_INSTANCE_FILES_UNLISTABLE_TYPE_SHOWN_VAR_1)} Artifact type, described below as the type's current release stands; this Artifact may be on an earlier release. The files listed below are the type's, not this Artifact's: the Artifact may hold files of its own that can't be seen here, so don't treat it as empty and don't publish over its files. The type's instructions (${TOOL_RESULT_ARTIFACT_INSTANCE_FILES_UNLISTABLE_TYPE_SHOWN_VAR_2}) and its reference pages (the .md files under artifact-type/) can be read by \`path\` with this Artifact's url or the type's; they are shown, not saved, and cut at ${TOOL_RESULT_ARTIFACT_INSTANCE_FILES_UNLISTABLE_TYPE_SHOWN_VAR_3.toLocaleString("en-US")} characters, and a file that is too large or not text can't be read here.${TOOL_RESULT_ARTIFACT_INSTANCE_FILES_UNLISTABLE_TYPE_SHOWN_VAR_4}

