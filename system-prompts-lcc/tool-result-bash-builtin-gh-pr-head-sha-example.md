<!--
name: 'Tool Result: Built-in gh PR head sha example'
description: >-
  Example gh api pulls/<number> call in the pr checks guidance, noting head.sha
  is the <sha> for the check-runs call.
ccVersion: 2.1.340
-->
gh api repos/{owner}/{repo}/pulls/<number>  # <sha> of a pull request: its head.sha
