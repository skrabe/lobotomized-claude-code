<!--
name: 'Slash Command: /steward Windows Pre-3.12 Python CWD Risk'
description: >-
  /steward preflight refusal explaining Windows Python before 3.12 searches the
  checkout before PATH and advising Python 3.12+ or removing the hook command.
ccVersion: 2.1.340
-->
. On Windows a Python before 3.12 looks for programs in the working folder, here this checkout, before PATH, so it could start a file that a merge brings. To watch, put Python 3.12 or later first on PATH, or point that command at one, or take the command out (/hooks lists the hooks), 
