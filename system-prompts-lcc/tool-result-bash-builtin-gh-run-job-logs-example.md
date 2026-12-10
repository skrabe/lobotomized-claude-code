<!--
name: 'Tool Result: Built-in gh run job logs example'
description: >-
  Example gh api actions/jobs/<job-id>/logs call for gh run view --log, noting
  the session proxy follows GitHub's redirect for it.
ccVersion: 2.1.340
-->
gh api repos/{owner}/{repo}/actions/jobs/<job-id>/logs  # --log: one job's log, where this session's GitHub proxy follows GitHub's redirect for it
