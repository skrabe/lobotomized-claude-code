<!--
name: 'Slash Command: REVIEW.md git read failed'
description: Why REVIEW.md was not followed when git could not read it at the commit
ccVersion: 2.1.334
variables:
  - SLASH_COMMAND_REVIEW_MD_GIT_READ_FAILED_VAR_0
  - SLASH_COMMAND_REVIEW_MD_GIT_READ_FAILED_VAR_1
-->
git couldn't read it at ${SLASH_COMMAND_REVIEW_MD_GIT_READ_FAILED_VAR_0} in this clone. To see why, stop any commands Claude is still running here, in any session, then run \`git show ${SLASH_COMMAND_REVIEW_MD_GIT_READ_FAILED_VAR_0}:${SLASH_COMMAND_REVIEW_MD_GIT_READ_FAILED_VAR_1}\` in your own terminal. In a partial clone, that command also downloads it
