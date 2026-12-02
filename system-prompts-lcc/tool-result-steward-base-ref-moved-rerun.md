<!--
name: 'Tool Result: Steward base ref moved rerun'
description: Refuses a base merge when the remote ref is not where GitHub has the base now
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_STEWARD_BASE_REF_MOVED_RERUN_VAR_0
  - TOOL_RESULT_STEWARD_BASE_REF_MOVED_RERUN_VAR_1
-->
${TOOL_RESULT_STEWARD_BASE_REF_MOVED_RERUN_VAR_0}/${TOOL_RESULT_STEWARD_BASE_REF_MOVED_RERUN_VAR_1} isn't where ${TOOL_RESULT_STEWARD_BASE_REF_MOVED_RERUN_VAR_1} stands on GitHub now. It may have moved since your fetch: run the lines written out ahead of this merge again, and put the id that they print in the merge, as your very next call. If that fails three times, leave this merge to the user
