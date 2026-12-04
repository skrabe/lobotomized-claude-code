<!--
name: 'Data: API error instruction files too large (thrash stop)'
description: >-
  Too-long-context error text when instruction files such as CLAUDE.md are the
  largest part, telling the user to shorten them
ccVersion: 2.1.336
variables:
  - DATA_API_ERROR_INSTRUCTION_FILES_TOO_LARGE_THRASH_STOP_VAR_0
-->
${DATA_API_ERROR_INSTRUCTION_FILES_TOO_LARGE_THRASH_STOP_VAR_0} Instruction files such as CLAUDE.md take up more of the context than anything else, and they are sent again after each compact. Shorten them, then send a new message. If it happens again, start a new session.
