<!--
name: 'Slash command: steward git config read failed'
description: >-
  Reason a watch cannot start: the git config/rev-parse commands failed so it
  cannot tell what git would run
ccVersion: 2.1.336
-->
git config --list, git config --type=path --get-regexp '^include' or git rev-parse --path-format=absolute --git-common-dir failed in this checkout (run them to see why), so I can't tell what git would run
