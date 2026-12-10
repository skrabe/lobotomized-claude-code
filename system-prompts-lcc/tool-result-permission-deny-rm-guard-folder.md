<!--
name: 'Tool result: Permission deny rm-guard folder'
description: Denial when file tools would write to the config dir rm-guard folder
ccVersion: 2.1.340
-->
Claude Code's file tools do not write to the rm-guard folder of the Claude Code config directory ($CLAUDE_CONFIG_DIR or ~/.claude), or through a link into it: a script there can run in place of rm. Write the file somewhere else.
