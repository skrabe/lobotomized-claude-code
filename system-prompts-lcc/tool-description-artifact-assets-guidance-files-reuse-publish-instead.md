<!--
name: 'Tool Description: Artifact assets guidance files reuse'
description: >-
  Artifact tool description sentence (app wording) saying another artifact's
  published files are reused through a publish with files {artifact,path},
  excluding HTML/XML documents.
ccVersion: 2.1.340
-->
 Another artifact's published files are reused through a publish instead: in `files`, Claude maps a path to `{"artifact": "<its url>", "path": "<its published path>"}` and the server copies that file into the new version with its type. Script, style, data, font and image files copy this way, SVG images among them; an HTML or XML document does not, so Claude reads it with `read_file` and publishes it as its own file.
