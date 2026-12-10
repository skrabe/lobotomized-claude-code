<!--
name: 'System Reminder: /steward git merge dangling-commit recovery guidance'
description: >-
  Recovery guidance in /steward merge refusal explaining how git saves aborted
  uncommitted changes as a dangling commit recoverable via git fsck and git
  restore.
ccVersion: 2.1.340
-->
, as it did just before. As git gives up on a merge it saves such changes in a commit, which by its defaults it keeps for at least two weeks. The way back: stop any commands Claude is still running here, in any session. Then git fsck lists that commit as a "dangling commit", with its id. git log -1 ID shows its date and its subject, "WIP on BRANCH: ...". There can be several, one from each merge that ran beside uncommitted changes: this merge's is the newest unless another has run since, and git diff --stat HEAD ID lists the files that each holds. git restore --source=ID -- FILE brings one of them back, over what that file holds now.
