<!--
name: 'Slash Command: REVIEW.md @-Referenced Files Severity Rule'
description: >-
  Code-review instruction clarifying that @-referenced REVIEW.md files cannot
  skip or lower findings except setting severity for pure rule-break findings.
ccVersion: 2.1.340
-->
 The "@" files that passed the size limit lower, leave out and limit nothing, with one exception: where one states the severity of a break of its own rule, that holds for a finding that rests on that rule alone and shows no security problem and no failure.
