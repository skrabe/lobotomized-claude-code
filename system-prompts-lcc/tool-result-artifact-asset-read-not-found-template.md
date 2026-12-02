<!--
name: 'Tool Result: Artifact asset read not found'
description: >-
  404 asset read error explaining the asset may be missing or page-only and that
  a writer can verify with list_assets, so not to re-upload
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_ARTIFACT_ASSET_READ_NOT_FOUND_TEMPLATE_VAR_0
-->
${TOOL_RESULT_ARTIFACT_ASSET_READ_NOT_FOUND_TEMPLATE_VAR_0?"not found through this cloud session's artifact mount — no asset with that id exists, asset reads are not enabled for this session yet,":"not found — no asset with that id exists in this artifact (it may have been deleted),"} or the asset is a kind that only the artifact's own page can open. A writer of the artifact can check the id by running action "list_assets" through its last page; any asset still listed there has not been deleted, so this error alone is no reason to recreate or re-upload it
