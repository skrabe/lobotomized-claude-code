<!--
name: Artifact read persist-failed writer clause
description: >-
  Writer-only tail warning that the summary cannot be republished from and that
  a repeated disk-save failure should be reported to the user.
ccVersion: 2.1.340
-->
 — this summary cannot be republished from; a publish to this artifact will try to hand you its full source first, and if saving to disk keeps failing here, tell the user
