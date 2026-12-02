<!--
name: 'Stored login held back: profile overruled'
description: >-
  Error that nothing was sent because a key, token or provider set since the
  session began would replace its sign-in.
ccVersion: 2.1.334
-->
Nothing was sent: a key, token, or provider set since this session began would replace its sign-in. To find it, check /status, then the "env" block of the settings files, including ANTHROPIC_CUSTOM_HEADERS. Remove it, then send again. If nothing is sent again, exit and run claude --resume. Until it's removed, a new or resumed session may use it.
