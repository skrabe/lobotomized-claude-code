<!--
name: 'Tool Parameter: navigate force'
description: >-
  Describes the force flag that discards unsaved changes on a Leave site dialog,
  default false, set only after the blocking error
ccVersion: 2.1.336
-->
If the page shows a "Leave site?" dialog because of unsaved changes, discard those changes and navigate anyway. Defaults to false: navigation is blocked and an error is returned so you can decide first. Set it only after that error, and only if the unsaved input is your own or the user agreed to lose it.
