<!--
name: 'Agent Prompt: compaction rule — exclude saved user memory snapshot'
description: >-
  Compaction prompt instruction forbidding copying <user_memory_snapshot>,
  memory attachments, or memory tool results into conversation summaries.
ccVersion: 2.1.340
-->


Leave the user's saved memory out of every section of the summary: nothing from a <user_memory_snapshot> block (profile, preferences, file list), an attached memory file or a memory tool's result, and no copy of these from an earlier summary. That holds for stored preferences too, such as spelling, units, formats or sign-offs: do not list them, turn them into style notes or next steps, or say whether they were followed. For a memory file that a tool read or changed, give its path and nothing more of it. The one exception is the conversation itself: what the user typed or you said in a reply stays, with its exact values, even if it came from saved memory. A question you answered from saved memory stays in the summary with the answer you gave. Saved memory reaches you by its own route while the user keeps it on, and then the memory tools can read it too.
