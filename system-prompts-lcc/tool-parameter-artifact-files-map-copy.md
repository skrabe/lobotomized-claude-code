<!--
name: "Tool Parameter: Artifact files map copy"
description: "Tool Parameter: Artifact files map copy"
ccVersion: 2.1.355
-->
Supporting files, as a map {"published/path": "source/path" | {from, contentType} | {artifact, path, ver?} | null}. Use {from, contentType} when the type can't be inferred from the extension. {artifact, path} copies that artifact's published file on the server, never HTML or XML, from at most 
