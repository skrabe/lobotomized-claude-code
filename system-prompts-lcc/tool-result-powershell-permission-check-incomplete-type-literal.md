<!--
name: 'Tool Result: PowerShell permission check incomplete (type literal)'
description: >-
  Explains Claude Code couldn't fully check a PowerShell command whose text may
  read as a type, and how to rewrite it
ccVersion: 2.1.336
-->
Claude Code couldn't fully check this command against your permission rules. Security software or a slow start can cause this for text that PowerShell may read as a type, such as [#12], [name, path], or the word class, enum, or configuration. Quoted text counts, and the same command gets the same answer again. Write #12 in place of [#12], for example, or run the part with such a word by itself.
