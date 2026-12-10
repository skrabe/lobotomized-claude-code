<!--
name: 'Tool Result: Artifact capability declared under both spellings'
description: >-
  First fragment of the ArtifactInputError message returned to the model when a
  publish declares both `artifact` and `self` with different configs.
ccVersion: 2.1.340
-->
capabilities declares both `artifact` and `self` — two spellings of the same capability — with different configs. Declare it once (canonically `artifact: {}`).
