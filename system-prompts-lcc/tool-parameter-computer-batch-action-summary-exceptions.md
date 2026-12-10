<!--
name: 'Tool Parameter: computer/app batch action_summary (exceptions list)'
description: >-
  Schema description for the action_summary field on computer_batch/app_batch
  action items, stating it must be set on every action except the tool-specific
  mouse-only/no-op actions
ccVersion: 2.1.340
variables:
  - TOOL_PARAMETER_COMPUTER_BATCH_ACTION_SUMMARY_EXCEPTIONS_VAR_1
  - TOOL_PARAMETER_COMPUTER_BATCH_ACTION_SUMMARY_EXCEPTIONS_VAR_2
  - TOOL_PARAMETER_COMPUTER_BATCH_ACTION_SUMMARY_EXCEPTIONS_VAR_3
-->
A few words saying what this action does and to what, for example 'Sends the drafted reply to pat@example.com' or 'Opens the Filters menu'. Set it on every action except ${TOOL_PARAMETER_COMPUTER_BATCH_ACTION_SUMMARY_EXCEPTIONS_VAR_1(TOOL_PARAMETER_COMPUTER_BATCH_ACTION_SUMMARY_EXCEPTIONS_VAR_2)}. ${TOOL_PARAMETER_COMPUTER_BATCH_ACTION_SUMMARY_EXCEPTIONS_VAR_3}
