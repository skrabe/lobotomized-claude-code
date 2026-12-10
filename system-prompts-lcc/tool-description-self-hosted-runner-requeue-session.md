<!--
name: 'Tool Description: Self-hosted runner requeue session'
description: >-
  Describes requeuing an assigned self-hosted runner session away from a failing
  runner and surfacing the equivalent Admin UI path.
ccVersion: 2.1.340
-->
Requeue an assigned session onto a different runner. Appends the observed runner to the session's excluded_runner_ids so the queue pop doesn't immediately hand it back.
