<!--
name: 'Data: sandbox.network.strictAllowlist setting description (part 2 of 4)'
description: >-
  Description of the `sandbox.network.strictAllowlist` setting in Claude Code's
  settings JSON schema. The model reads it through /update-config and settings
  validation errors; it is also shown to users in the settings help.
ccVersion: 2.1.340
-->
Enforced for sandboxed commands only — in-process tools such as WebFetch are not gated by this setting. Only honored from user, managed/policy, or CLI (--settings) settings — 
