<!--
name: 'Data: Steward watch agent hook reason'
description: >-
  Why a /steward watch is limited: the session's agent sets a hook that can
  allow calls, and a repository can bring such an agent
ccVersion: 2.1.340
-->
the agent that this session runs as sets a PreToolUse or PermissionRequest hook on shell commands, skills, the watch's timer, or messages and questions to you. If that hook answers "allow" or changes the call, the call can run with nothing else asking, and a repository can bring such an agent
