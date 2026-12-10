<!--
name: 'Slash Command: /ship — git hook may send left-out files'
description: >-
  Warning emitted by /ship that a git hook may run on push and send files left
  out of the commit.
ccVersion: 2.1.340
-->
A git hook may now run at the push, and it could send the files left out of the commit. Remove it, or commit those files yourself, then run /ship again.
