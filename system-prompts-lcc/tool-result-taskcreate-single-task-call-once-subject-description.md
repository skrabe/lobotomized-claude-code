<!--
name: 'Tool Result: TaskCreate call once per task (subject and description)'
description: >-
  Validation steer that tells the model to call TaskCreate once per task,
  passing subject and description as top-level string parameters
ccVersion: 2.1.340
-->
TaskCreate creates ONE task per call and has no `tasks` or `todos` parameter. Call TaskCreate once per task, passing `subject` (a brief title) and `description` (what needs to be done) as top-level string parameters.
