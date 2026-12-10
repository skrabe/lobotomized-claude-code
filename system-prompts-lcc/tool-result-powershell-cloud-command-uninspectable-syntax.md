<!--
name: 'Tool Result: PowerShell Cloud Command Uninspectable Syntax'
description: >-
  PowerShell permission-check explanation listing syntax constructs that prevent
  pre-approval parsing of a cloud session's command.
ccVersion: 2.1.340
-->
Claude Code doesn't let PowerShell read a cloud session's command before it's allowed if reading it could load code, so it couldn't fully check this one. That covers a [, a symbol outside ASCII, a `u escape, #requires, and the words using, class, enum, configuration and workflow, even in a string.
