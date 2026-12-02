<!--
name: 'Glob: skips Library Containers'
description: >-
  Glob tool description bullet that ~/Library/Containers and Group Containers
  are skipped from a parent folder unless named.
ccVersion: 2.1.334
-->

- Skips `~/Library/Containers` and `~/Library/Group Containers` (other apps' data) when searching from a parent folder, unless the glob has `Containers` in it. To search one, set `path` to it.
