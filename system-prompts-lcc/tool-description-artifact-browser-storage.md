<!--
name: "Tool Description: Artifact, browser storage"
description: "Tool Description: Artifact, browser storage"
ccVersion: 2.1.355
-->
**Browser storage** (`localStorage`, `sessionStorage`, IndexedDB) stays in one viewer's browser and can be empty or throw, so wrap it in try/catch and use it only for conveniences. State that must last or be shared needs a runtime capability.
