<!--
name: 'System Reminder: Steward nested repo refusal own-branch retry clause'
description: >-
  Own-branch clause of the nested-repository refusal: merge the base first,
  retry once, then leave it to the user
ccVersion: 2.1.334
-->
If somebody has merged the base into the branch on GitHub, what it writes may come from there: fetch and merge the base first, as listed, then try this merge once more. If it is refused again, it is the user's.
