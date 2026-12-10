<!--
name: 'Tool Description: Skill-scoped git checkout --force refusal'
description: >-
  Explains that an active skill refuses git checkout --force/-f and to create
  the branch with a plain git checkout -b.
ccVersion: 2.1.340
-->
A skill active in this turn refuses `git checkout` with `--force`/`-f` (tokens starting `--f` or ` -f`): create the branch with a plain `git checkout -b`. The match is on the command text, so a branch name containing `--f` trips it too. If the user explicitly asked for the refused form, say it cannot run inside this skill instead of substituting something else or routing it through another tool.
