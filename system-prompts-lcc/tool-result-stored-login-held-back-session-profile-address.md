<!--
name: 'Stored login held back: base URL changed'
description: >-
  Error that nothing was sent because ANTHROPIC_BASE_URL changed since the
  session started.
ccVersion: 2.1.334
-->
Nothing was sent: ANTHROPIC_BASE_URL (see /status) was changed from what Claude Code started with. It usually comes from the "env" block of a settings file. Remove it there, then exit and run claude --resume. If you resume before removing it, this session and its sign-in may go to the new address.
