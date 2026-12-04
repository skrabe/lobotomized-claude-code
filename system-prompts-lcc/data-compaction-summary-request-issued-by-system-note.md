<!--
name: 'Data: Compaction summary request issued by system note'
description: >-
  Note telling the summarizer the request came from the system, not the user,
  and user-stated requests stay in the summary
ccVersion: 2.1.336
variables:
  - DATA_COMPACTION_SUMMARY_REQUEST_ISSUED_BY_SYSTEM_NOTE_VAR_0
  - DATA_COMPACTION_SUMMARY_REQUEST_ISSUED_BY_SYSTEM_NOTE_VAR_1
  - DATA_COMPACTION_SUMMARY_REQUEST_ISSUED_BY_SYSTEM_NOTE_VAR_2
-->
 This summarization request itself${DATA_COMPACTION_SUMMARY_REQUEST_ISSUED_BY_SYSTEM_NOTE_VAR_0?DATA_COMPACTION_SUMMARY_REQUEST_ISSUED_BY_SYSTEM_NOTE_VAR_1:""} was issued by the system to compact context, not by the user, and is not part of the conversation: do not list, quote, or describe it, or any earlier request to write such a summary, as a user message, pending task, current work, or next step. Nothing else is such a request: a request, limit or instruction that the user stated stays in the summary. Any user text that precedes it in the same message still counts as a user message.${DATA_COMPACTION_SUMMARY_REQUEST_ISSUED_BY_SYSTEM_NOTE_VAR_2}
