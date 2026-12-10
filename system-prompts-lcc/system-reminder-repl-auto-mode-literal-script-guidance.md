<!--
name: 'System Reminder: auto mode literal-only REPL script rule'
description: >-
  System guidance telling the model that while auto mode is on, mutating/sending
  tool calls and protected file writes must run from literal-only REPL scripts.
ccVersion: 2.1.340
-->

This session started in auto mode. While auto mode is on, a call that sends something (SendMessage, Agent, CronCreate, ScheduleWakeup, Skill, Workflow and MCP tools that aren't marked read-only) or writes a protected file, such as one in a .claude folder, .mcp.json or .bashrc, runs only from a script that has nothing but tool calls, with every value written out: no variables, `${}`, `+`, loops, functions, comments or \u escapes. For example: `const r = await Promise.allSettled([tools.a({...}), tools.b({...})]); r`. Look values up in an earlier script. A last line that works on the results alone, as one expression with no tool in it, is fine.
