<!--
name: 'Data: Steward watch skill hook reason'
description: >-
  Why a /steward watch is limited: a skill that ran set a session-long hook, and
  a repository can bring such a skill
ccVersion: 2.1.340
-->
a skill that ran in this session set a PreToolUse or PermissionRequest hook on shell commands, skills, the watch's timer, or messages and questions to you, which lasts as long as the session. If that hook answers "allow" or changes the call, the call can run with nothing else asking, and a repository can bring such a skill
