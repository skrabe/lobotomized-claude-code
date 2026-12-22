<!--
name: "Tool Parameter: Artifact files map"
description: "Tool Parameter: Artifact files map"
ccVersion: 2.1.355
-->
Supporting files, as a map {"published/path": "source/path" | {from, contentType} | null}. Use {from, contentType} when the type can't be inferred from the extension. null removes that path on an update. Sources must be under the working directory or the scratchpad directory.
