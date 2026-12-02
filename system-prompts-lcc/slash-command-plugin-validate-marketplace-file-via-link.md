<!--
name: 'Slash command: plugin validate marketplace file reached by link'
description: >-
  Plugin validate error saying the marketplace file is reached via a link that
  could leave the repo or enter .git, so it won't be added or loaded from git.
ccVersion: 2.1.334
-->
This file is reached by a link that could lead outside the repository or into .git, so what it holds can change without a new commit. Claude Code won't add or load this marketplace from git. Commit the file itself, not a link.
