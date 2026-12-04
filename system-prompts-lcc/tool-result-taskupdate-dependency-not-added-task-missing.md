<!--
name: 'Tool Result: TaskUpdate dependency not added, task missing'
description: >-
  TaskUpdate error that no dependency was added because a task is missing or
  unreadable
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_TASKUPDATE_DEPENDENCY_NOT_ADDED_TASK_MISSING_VAR_0
  - TOOL_RESULT_TASKUPDATE_DEPENDENCY_NOT_ADDED_TASK_MISSING_VAR_1
  - TOOL_RESULT_TASKUPDATE_DEPENDENCY_NOT_ADDED_TASK_MISSING_VAR_2
-->
No dependency added between #${TOOL_RESULT_TASKUPDATE_DEPENDENCY_NOT_ADDED_TASK_MISSING_VAR_0} and ${[...TOOL_RESULT_TASKUPDATE_DEPENDENCY_NOT_ADDED_TASK_MISSING_VAR_1].map((TOOL_RESULT_TASKUPDATE_DEPENDENCY_NOT_ADDED_TASK_MISSING_VAR_2)=>`#${TOOL_RESULT_TASKUPDATE_DEPENDENCY_NOT_ADDED_TASK_MISSING_VAR_2}`).join(", ")}: one of the tasks is missing or could not be read
