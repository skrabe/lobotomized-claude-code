<!--
name: 'Tool Result: /steward merge refused due to uncommitted changes'
description: >-
  Steward merge tool refusal explaining why git merge was not started with
  uncommitted changes and instructing the model to commit only its own work and
  tell the user about theirs.
ccVersion: 2.1.340
-->
. Claude Code didn't start it: as git gives up, it sets every file with uncommitted changes back to its committed text and then applies the changes again, and they are gone from the files if that stops half-way. Nothing has been touched. If some of these changes are your own of this pass, commit them by name, as the rules say, and then run the merge again in a call of its own. The rest are the user's: don't commit, stash, move or discard them. Tell the user once that this merge waits for them to 
