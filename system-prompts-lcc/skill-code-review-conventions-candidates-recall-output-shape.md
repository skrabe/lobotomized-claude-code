<!--
name: 'Skill: Code Review Conventions Candidates Output Shape (Recall Mode)'
description: >-
  Code-review recall-mode note stating conventions candidates use the output's
  file/line/summary shape and rank below correctness bugs under the output cap.
ccVersion: 2.1.340
-->
Conventions candidates use the output's `file`/`line`/`summary` shape; in
`failure_scenario`, state which CLAUDE.md rule is broken instead of a crash.
Correctness bugs always outrank conventions findings when the output cap
forces a cut.
