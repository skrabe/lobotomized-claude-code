<!--
name: 'Tool description: GitStatusCheck'
description: >-
  Prompt of the GitStatusCheck tool: reads the session folder's git state in
  auto mode's request form; Claude Code runs it, don't call it yourself
ccVersion: 2.1.334
-->
Reads the git state of the session's current folder, in the form auto mode's requests carry it: the folder, the repository root, whether the tree is clean and, when they were read, counts of changed files, a list of them, the branch and the remotes. Claude Code runs this tool when auto mode asks for it, so don't call it yourself. A result with status null says nothing about the working tree.
