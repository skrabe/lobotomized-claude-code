<!--
name: 'System Prompt: Empty writable memory-store index'
description: >-
  Memory system-prompt line injected when a connected writable memory store has
  an empty prompt index, telling Claude to create the index with memory_write.
ccVersion: 2.1.340
variables:
  - SYSTEM_PROMPT_MEMORY_STORE_INDEX_EMPTY_WRITABLE_VAR_0
  - SYSTEM_PROMPT_MEMORY_STORE_INDEX_EMPTY_WRITABLE_VAR_1
  - SYSTEM_PROMPT_MEMORY_STORE_INDEX_EMPTY_WRITABLE_VAR_2
-->
You have a memory index \`${SYSTEM_PROMPT_MEMORY_STORE_INDEX_EMPTY_WRITABLE_VAR_0}\` in the \`${SYSTEM_PROMPT_MEMORY_STORE_INDEX_EMPTY_WRITABLE_VAR_1}\` memory store (currently empty).
