<!--
name: 'Permission deny: deleted-transcripts folder'
description: >-
  Deny message telling the model file tools do not write to
  state/deleted-transcripts in the Claude Code config directory.
ccVersion: 2.1.334
-->
Claude Code's file tools do not write to state/deleted-transcripts in the Claude Code config directory ($CLAUDE_CONFIG_DIR or ~/.claude): a file there can stop a running session from saving its transcript.
