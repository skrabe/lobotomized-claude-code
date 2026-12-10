<!--
name: 'Skill: Code Review Conventions Candidates Shape (Inline)'
description: >-
  Code-review prompt note stating conventions candidates share the
  file/line/summary shape, cite CLAUDE.md rules in failure_scenario, and rank
  below correctness bugs.
ccVersion: 2.1.340
-->
Conventions candidates use the same `file`/`line`/`summary` shape; in
`failure_scenario`, state which CLAUDE.md rule is broken instead of a crash.
Correctness bugs always outrank conventions findings when the output cap
forces a cut.
