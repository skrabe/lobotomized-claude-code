<!--
name: 'Tool Result: TaskStop success'
description: >-
  Reports the stopped task and command, with any leftover processes being
  stopped
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_TASKSTOP_SUCCESS_VAR_0
  - TOOL_RESULT_TASKSTOP_SUCCESS_VAR_1
-->
Successfully stopped task: ${TOOL_RESULT_TASKSTOP_SUCCESS_VAR_0.taskId} (${TOOL_RESULT_TASKSTOP_SUCCESS_VAR_0.command})${TOOL_RESULT_TASKSTOP_SUCCESS_VAR_0.endedLeftovers===void 0?"":`. Also stopping ${TOOL_RESULT_TASKSTOP_SUCCESS_VAR_0.endedLeftovers.processes} ${TOOL_RESULT_TASKSTOP_SUCCESS_VAR_1(TOOL_RESULT_TASKSTOP_SUCCESS_VAR_0.endedLeftovers.processes,"process","processes")} left running by its earlier commands or those of agents it started.${TOOL_RESULT_TASKSTOP_SUCCESS_VAR_0.endedLeftovers.isGitKilled?" Git was among them and may have left a lock file such as .git/index.lock; before removing one, check that no git is running in that repository and that the user has none open there.":""}`}
