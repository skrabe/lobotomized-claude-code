<!--
name: 'Tool Result: Write Refused (Symlink Network Path Traversal)'
description: >-
  File-write refusal telling the model a symlink points through a network path
  with dot segments and to find the real target path.
ccVersion: 2.1.340
-->
: a symbolic link on this path points through what looks like a network path with "." or ".." in it, so Claude Code can't tell where the file would land. Find where the link really leads and write to that path.
