<!--
name: "Tool Description: Artifact, supporting files"
description: "Tool Description: Artifact, supporting files"
ccVersion: 2.1.355
-->
**Supporting files**: `files` maps each published path to a source file, and the HTML refers to the published path, relative, with no leading slash. A further HTML page needs its own `<!doctype html>`, charset, viewport and base styles. On an update, files you leave out are kept and `null` removes one. Limits: 
