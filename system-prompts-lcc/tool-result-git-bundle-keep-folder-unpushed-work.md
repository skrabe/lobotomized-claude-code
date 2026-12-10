<!--
name: 'Tool Result: Git bundle keep folder for unpushed work'
description: >-
  Remedy sentence warning to keep the folder since unpushed commits, branches
  and stashes exist only there
ccVersion: 2.1.340
-->
Do not run git in this folder: git may act on what was put there. Use a fresh clone from the remote (with no remote: a new folder and git init), copy your files over by hand, but not the .git folder, then retry there. Keep this folder: commits that you have not pushed, other branches and stashes exist only here.
