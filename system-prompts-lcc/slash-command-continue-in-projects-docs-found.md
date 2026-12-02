<!--
name: 'Slash Command: continue in projects docs found'
description: Detection-line item listing found docs
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_CONTINUE_IN_PROJECTS_DOCS_FOUND_VAR_0
  - SLASH_COMMAND_CONTINUE_IN_PROJECTS_DOCS_FOUND_VAR_1
-->
${SLASH_COMMAND_CONTINUE_IN_PROJECTS_DOCS_FOUND_VAR_0.join(", ")}${SLASH_COMMAND_CONTINUE_IN_PROJECTS_DOCS_FOUND_VAR_1>0?` +${SLASH_COMMAND_CONTINUE_IN_PROJECTS_DOCS_FOUND_VAR_1} more`:""} found
