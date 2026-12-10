<!--
name: 'Slash Command: Plugin Validate (__MACOSX Path Segment)'
description: >-
  Plugin validation diagnostic warning that a path segment matching __MACOSX is
  stripped by claude.ai when storing a plugin.
ccVersion: 2.1.340
-->
has a part that a disk can read as __MACOSX, and claude.ai removes folders of that name when it stores a plugin, so a stored copy may lack this file or load another in its place.
