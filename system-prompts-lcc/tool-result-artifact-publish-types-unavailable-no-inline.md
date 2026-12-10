<!--
name: 'Tool Result: Artifact publish types unavailable without inline content'
description: >-
  Refuses a no-file publish when creating from a type is unavailable, so the
  agent must write the HTML page itself.
ccVersion: 2.1.340
-->
file_path required to publish. Write the page to an .html file, then call again with its path as `file_path`. There is no inline content parameter, and creating an Artifact from a type is not available in this session, so build the page yourself.
