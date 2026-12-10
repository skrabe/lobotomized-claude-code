<!--
name: 'TaskCreate Description: Teammate Assignment Notes'
description: >-
  Conditional bullet block built in the TaskCreate prompt builder and
  interpolated into the TaskCreate tool description when teams are enabled
  (Bs()): a slotted description-detail bullet (chosen by the description mode)
  plus assigning owners via TaskUpdate.
ccVersion: 2.1.340
-->
- Include enough detail in the description for another agent to understand and complete the task
- New tasks are created with status 'pending' and no owner - use TaskUpdate with the `owner` parameter to assign them
