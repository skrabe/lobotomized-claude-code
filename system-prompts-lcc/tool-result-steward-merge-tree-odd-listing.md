<!--
name: 'Tool Result: Steward merge tree odd listing'
description: Leaves a merge to the user when the tree lists files in a way git never writes
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_STEWARD_MERGE_TREE_ODD_LISTING_VAR_0
-->
${TOOL_RESULT_STEWARD_MERGE_TREE_ODD_LISTING_VAR_0}, or the commit checked out here, lists its files in a way that git itself never writes, such as one folder twice, so this merge could put files on the disk that nothing has checked. Leave this merge to the user. Tell them once that it may hide files, that git fsck and git diff HEAD ${TOOL_RESULT_STEWARD_MERGE_TREE_ODD_LISTING_VAR_0} show them, to merge it only if they trust whoever pushed it, and that if their merge ends this watch, they run /steward again. Go on with the rest, and don't try it again until the branch has moved on
