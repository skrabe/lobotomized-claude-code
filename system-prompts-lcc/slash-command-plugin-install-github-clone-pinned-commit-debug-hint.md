<!--
name: 'Slash Command: plugin install GitHub clone pinned-commit debug hint'
description: >-
  Tail of the plugin GitHub clone failure saying git could not get the pinned
  commit and suggesting a re-run with --debug-file
ccVersion: 2.1.336
variables:
  - SLASH_COMMAND_PLUGIN_INSTALL_GITHUB_CLONE_PINNED_COMMIT_DEBUG_HINT_VAR_0
-->
${SLASH_COMMAND_PLUGIN_INSTALL_GITHUB_CLONE_PINNED_COMMIT_DEBUG_HINT_VAR_0?"":": git couldn't get the pinned commit"} (re-run with \`--debug-file <path>\` right after \`claude\` to log why)
