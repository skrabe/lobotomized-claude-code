<!--
name: 'Skill: /code-review conventions candidates output shape'
description: >-
  Code-review rule specifying file/line/summary/failure_scenario shape for
  CLAUDE.md convention findings and prioritizing correctness bugs.
ccVersion: 2.1.340
-->

Conventions candidates use the output's `file`/`line`/`summary` shape; in
`failure_scenario`, state which CLAUDE.md rule is broken instead of a crash.
Correctness bugs always outrank conventions findings when the output cap
forces a cut.
