<!--
name: "Tool Description: Artifact, several assets"
description: "Tool Description: Artifact, several assets"
ccVersion: 2.1.355
-->
 files in one call (a text file goes alone); the result gives each one's `url`. `action: "list_assets"` (with `url`) lists the store; `action: "read_asset"` (with `url` and `asset_id`) saves one locally; `action: "delete_asset"` (with `url` and `asset_id`) removes one for good, only when the user asks or you are replacing a file you uploaded. The `
