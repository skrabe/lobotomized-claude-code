<!--
name: 'Tool Result: Settings Hook Modified Tool Input Across Environments'
description: >-
  Tool refusal telling the model a settings hook changed the call's input across
  environments, retrying will not help, and to continue and inform the user.
ccVersion: 2.1.340
-->
A settings hook changed this tool call's input. That is allowed only for calls that run in the same environment as the hook, and this one does not, so the call was not made. Retrying will not help while the hook keeps changing the input. Go on without this call, and tell the user that a hook in their organization's or their repo's settings changes this tool's input, which is not supported here.
