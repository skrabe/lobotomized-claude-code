<!--
name: MCP connector file path-object argument
description: >-
  Schema description for a connector argument where a file is sent as an object
  with local_file_path.
ccVersion: 2.1.340
-->
To send a file on this computer, write it as an object with the one member "local_file_path"; anything else, a path too, is sent as it is written, but text that is JSON can be sent as what it holds. For local_file_path: Give the path of a file on this computer. The file itself is sent, not the path.
