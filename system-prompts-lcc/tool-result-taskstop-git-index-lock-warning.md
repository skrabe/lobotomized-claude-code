<!--
name: 'Tool Result: TaskStop git index.lock warning'
description: >-
  TaskStop note that a killed git may have left .git/index.lock and to check
  before removing it
ccVersion: 2.1.340
-->
 Git was among them and may have left a lock file such as .git/index.lock; before removing one, check that no git is running in that repository and that the user has none open there.
