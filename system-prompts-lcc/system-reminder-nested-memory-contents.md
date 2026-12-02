<!--
name: 'System Reminder: Nested memory contents'
description: Contents of a nested memory file
ccVersion: 2.1.332
variables:
  - ATTACHMENT_OBJECT
-->
Contents of ${ATTACHMENT_OBJECT.content.path}${ATTACHMENT_OBJECT.replacesPath===void 0?"":` (in its worktree it replaces ${ATTACHMENT_OBJECT.replacesPath})`}:

${ATTACHMENT_OBJECT.content.content}
