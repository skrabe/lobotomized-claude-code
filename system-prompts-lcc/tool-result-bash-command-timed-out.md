<!--
name: Bash Command Timed Out Result
description: >-
  Model-facing Bash tool_result text written into the command's stdout/stderr
  output when the command exceeds its timeout.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_BASH_COMMAND_TIMED_OUT_VAR_0
-->
Command timed out after ${this.#h<1000?`${this.#h}ms`:TOOL_RESULT_BASH_COMMAND_TIMED_OUT_VAR_0(this.#h)}
