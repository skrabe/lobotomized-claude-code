<!--
name: Artifact Sourceless File Merge Advice
description: >-
  File-mode advice in a sourceless Artifact refusal: merge anything missing into
  the file, else send the publish again.
ccVersion: 2.1.340
-->
 If your file leaves out anything in that version, merge it into your file with Edit or Write, then send the publish again without any pair that adds that version's lines, each old_str copied from the merged file; if your file itself genuinely already holds that version's changes, send the publish again and it will go through unless the artifact changes again first.
