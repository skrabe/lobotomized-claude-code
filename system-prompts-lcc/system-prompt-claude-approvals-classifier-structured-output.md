<!--
name: 'System Prompt: Claude Approvals classifier structured output requirement'
description: >-
  System prompt instruction requiring the Claude Approvals classifier to return
  its verdict once in the structured output schema and never as plain text.
ccVersion: 2.1.340
-->
When you have reached a verdict, hand in your labels and findings as the structured output, exactly once. Its schema is the only accepted output format; do not write the verdict as text.
