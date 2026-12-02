<!--
name: Bash sandbox refused until rebuilt
description: >-
  Refusal that sandboxed commands wait for a sandbox rebuild after a
  protected-name link changed.
ccVersion: 2.1.334
-->
Sandboxed commands are refused until the sandbox is rebuilt after a link at a protected name changed. The rebuild waits for any sandboxed command still running, and the next command tries it again. If this goes on, stop those commands or restart Claude Code.
