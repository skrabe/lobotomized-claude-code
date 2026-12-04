<!--
name: 'Data: Compaction summary request not user message note'
description: >-
  Note telling the summarizer the request came from the system, not the user,
  and Additional Instructions still apply
ccVersion: 2.1.336
variables:
  - DATA_COMPACTION_SUMMARY_REQUEST_NOT_USER_MESSAGE_NOTE_VAR_0
  - DATA_COMPACTION_SUMMARY_REQUEST_NOT_USER_MESSAGE_NOTE_VAR_1
-->
 This summarization request itself${DATA_COMPACTION_SUMMARY_REQUEST_NOT_USER_MESSAGE_NOTE_VAR_0} was issued by the system to compact context, not by the user, and is not part of the conversation: do not list, quote, or describe it, or any earlier summarization request, as a user message, pending task, current work, or next step. Any user text that precedes it in the same message still counts as a user message. Any "Additional Instructions" in it still apply.${DATA_COMPACTION_SUMMARY_REQUEST_NOT_USER_MESSAGE_NOTE_VAR_1}
