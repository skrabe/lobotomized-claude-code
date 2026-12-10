<!--
name: Artifact Known-Version Resubmission Guidance
description: >-
  Guidance after an Artifact refusal to merge edits onto the named version's
  source and publish the merged result, with the refetch-confirm clause slotted
  in.
ccVersion: 2.1.340
variables:
  - MERGE_TARGET_VERSION_PHRASE
-->
. Merge your edits onto ${MERGE_TARGET_VERSION_PHRASE} source (handed to you or read in the turn that refused this content; if neither, fetch the artifact's URL first) and publish the merged result. If your content genuinely already includes that version's changes, fetch the artifact's URL again to confirm it (re-Reading a file an earlier refusal handed you does not count; if that fetch's result says the version counts as viewed only once its saved file is Read, Read every line of that file first) and, once you have that fetch's result, publish again
