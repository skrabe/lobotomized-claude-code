<!--
name: 'Slash Command: REVIEW.md folders left out list'
description: Lists left-out folders with reasons their REVIEW.md was not read
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_REVIEW_MD_FOLDERS_LEFT_OUT_LIST_VAR_0
  - SLASH_COMMAND_REVIEW_MD_FOLDERS_LEFT_OUT_LIST_VAR_1
  - SLASH_COMMAND_REVIEW_MD_FOLDERS_LEFT_OUT_LIST_VAR_2
-->
${SLASH_COMMAND_REVIEW_MD_FOLDERS_LEFT_OUT_LIST_VAR_0.slice(0,3).join(", ")}${SLASH_COMMAND_REVIEW_MD_FOLDERS_LEFT_OUT_LIST_VAR_0.length>3?` and ${SLASH_COMMAND_REVIEW_MD_FOLDERS_LEFT_OUT_LIST_VAR_0.length-3} more`:""} (a symbolic link, missing from this clone, under a Read deny rule, past the ${SLASH_COMMAND_REVIEW_MD_FOLDERS_LEFT_OUT_LIST_VAR_1} folders with the most changed files, or past the ${SLASH_COMMAND_REVIEW_MD_FOLDERS_LEFT_OUT_LIST_VAR_2.toLocaleString("en-US")} bytes that folder files share)
