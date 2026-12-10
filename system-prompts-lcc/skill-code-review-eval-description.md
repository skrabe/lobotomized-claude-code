<!--
name: 'Skill: code-review eval description'
description: >-
  Skill description explaining when to load the code-review evaluation and
  REVIEW.md/classifier tuning skill.
ccVersion: 2.1.340
-->
Test code review on this repo's own past bugs. Builds an eval set from incidents, reverts, and fix PRs. Runs /code-review on it, explains what was missed, and tunes REVIEW.md. Use when the user asks how well code review works on their code, or asks about a code review eval set, run, or result. Also tests a Claude Approvals classifier (.claude/classifiers) on past PRs.
