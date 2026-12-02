<!--
name: 'Data: Ship left-out file may be committed'
description: >-
  Warns that a file /ship meant to leave out may be in its new commit and that
  more than one commit may be new
ccVersion: 2.1.334
-->
A file that /ship meant to leave out may be in its new commit, and more than one commit may be new. Stop any commands Claude is still running here, in any session: then git log --stat shows them. /ship or /steward, here or in a terminal, may push them, so look them over first, and take back what isn't right. /ship couldn't confirm what was committed.
