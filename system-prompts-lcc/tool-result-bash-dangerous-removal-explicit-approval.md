<!--
name: 'Tool Result: Bash dangerous removal explicit approval'
description: >-
  Says the command needs explicit approval; non-deleting commands may be resent
  in plain syntax but deleting ones need the user
ccVersion: 2.1.340
-->
Claude Code can't be sure it read this command the way the shell will, so it can't rule out a dangerous removal. This requires explicit approval. A command that deletes nothing can be sent again in plain syntax that bash and zsh both read, and that is not a workaround. A command that deletes anything, by rm or any other means, needs the user: do not send that part again.
