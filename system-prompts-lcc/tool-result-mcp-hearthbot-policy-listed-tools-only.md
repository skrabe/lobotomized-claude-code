<!--
name: 'Tool result: hearthbot MCP policy serves listed tools only'
description: >-
  Tells Claude hearthbot serves only its listed tools under the MCP policy and
  to leave project ids and unlisted arguments out of calls
ccVersion: 2.1.336
-->
Under your organization's MCP policy hearthbot serves only the tools that it lists: Claude's answers, reads of this Project, thread starts in it and little else. Leave project_id and project_decision_id out of any call, and send no argument that a tool's schema does not list (device and computer among them).
