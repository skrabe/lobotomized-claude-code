<!--
name: 'Data: /login Success Environment-Token Warning'
description: >-
  Model-visible /login output warning about an inherited CLAUDE_CODE_OAUTH_TOKEN
  and the session switching to newly obtained credentials.
ccVersion: 2.1.340
-->
CLAUDE_CODE_OAUTH_TOKEN was set in your environment when /login started. This session will use your new credentials, but if that variable is set in your shell profile or a Claude Code settings file, new `claude` sessions will keep using the old token until you remove it there.
