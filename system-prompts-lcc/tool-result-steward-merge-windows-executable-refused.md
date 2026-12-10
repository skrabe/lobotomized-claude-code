<!--
name: 'Tool Result: /steward merge refused — adds Windows executable or library file'
description: >-
  Steward merge tool refusal blocking merges that introduce Windows executables,
  DLLs, or manifest files and telling the model to leave the merge to the user.
ccVersion: 2.1.340
-->
this merge adds or moves in a file that Windows runs as code, or that tells a program where to find its libraries: a program (its name ends in .exe, .com, .bat or .cmd), a library (.dll, .ocx, .drv or .cpl), or a file beside a program (.exe.manifest or .exe.local). A program that one of Claude Code's hooks starts could run it, load it or be led by it, from this checkout, in place of the real one. Leave this merge to the user. Tell them so once, and tell them to stop any commands Claude is still running here, in any session, before they run git themselves, and to look at that file before they merge (git diff --name-only --no-renames --diff-filter=AT HEAD...
