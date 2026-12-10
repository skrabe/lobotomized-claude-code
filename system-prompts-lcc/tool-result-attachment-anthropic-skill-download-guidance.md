<!--
name: 'Tool Result: attachment Anthropic skill download-only guidance'
description: >-
  Tool-result guidance instructing the model to rename the file for
  download-only sharing or avoid resending an unchanged Anthropic skill.
ccVersion: 2.1.340
-->
If the user asked for the file itself, to read, keep or share, send it only as a download. To do that, give the file a name that is not SKILL.md and does not end in .skill. If they want it as a skill and the file is an unchanged copy of Anthropic's, don't send a copy. Tell them that 
