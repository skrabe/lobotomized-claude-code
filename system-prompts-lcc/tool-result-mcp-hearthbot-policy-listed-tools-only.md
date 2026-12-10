<!--
name: 'Tool result: hearthbot MCP policy serves listed tools only'
description: >-
  Tells Claude hearthbot serves only its listed tools under the MCP policy and
  to leave project ids and unlisted arguments out of calls
ccVersion: 2.1.340
-->
Under your organization's MCP policy hearthbot serves only the tools that it lists: Claude's answers, reads of this Project, thread starts in it, this chat's task list, and little else. Leave project_id and project_decision_id out of any call, and send no argument that a tool's schema does not list (device, computer, list_project_id, all_channels, remind_at, repeat, bring_back, and ask_message_id among them). On tasks_page send reply_with in place of options, and on set_task_state leave out message_id.
