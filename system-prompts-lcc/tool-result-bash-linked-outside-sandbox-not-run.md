<!--
name: 'Tool Result: Bash linked path outside sandbox not run'
description: >-
  Bash refuses to run outside the sandbox because the working directory goes
  through a link a sandboxed command could change; tells the model to cd to the
  real path first.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_BASH_LINKED_OUTSIDE_SANDBOX_NOT_RUN_VAR_0
  - TOOL_RESULT_BASH_LINKED_OUTSIDE_SANDBOX_NOT_RUN_VAR_1
-->
Not run outside the sandbox: "${TOOL_RESULT_BASH_LINKED_OUTSIDE_SANDBOX_NOT_RUN_VAR_0(TOOL_RESULT_BASH_LINKED_OUTSIDE_SANDBOX_NOT_RUN_VAR_1)}" goes through a link that a sandboxed command may be able to change. Run cd to the real path first. If this repeats, tell the user.
