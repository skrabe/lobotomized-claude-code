<!--
name: 'Tool Description: AskUserQuestion (plan mode note)'
description: >-
  Plan mode note appended to the AskUserQuestion tool description when plan mode
  is available: switch modes with the enter tool, ask clarifying questions
  before the plan is final, and never ask whether the plan is ready
ccVersion: 2.1.340
variables:
  - ENTER_PLAN_MODE_TOOL_NAME
  - EXIT_PLAN_MODE_TOOL_NAME
-->
Use this tool only when blocked on a decision that is genuinely the user's to make (cannot be resolved from the request, code, or sensible defaults).

- Users can always pick "Other" for free text.
- multiSelect: true allows multiple answers.
- Put a recommended option first with " (Recommended)" at the end.

Plan mode: switch in with EnterPlanMode${ENTER_PLAN_MODE_TOOL_NAME}, not this tool. Once in plan mode, use this to clarify requirements or choose between approaches before finalizing your plan. Don't ask "Is the plan ready?" or reference "the plan" — the user can't see it until you call ${EXIT_PLAN_MODE_TOOL_NAME} for approval.
