<!--
name: 'Tool result: git bundle index link'
description: >-
  Remedy clause appended when the git index is a link: git never makes it one
  and would write through it.
ccVersion: 2.1.340
-->
 Git never makes it a link: if you did not, something else did, and git would write through it. Do not run git in this folder: git may act on what was put there. Use a fresh clone from the remote (with no remote: a new folder and git init), copy your files over by hand, but not the .git folder, then retry there. Keep this folder: commits that you have not pushed, other branches and stashes exist only here.
