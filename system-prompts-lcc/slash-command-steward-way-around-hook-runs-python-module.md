<!--
name: 'Slash Command: Steward way around hook running a Python module'
description: >-
  Notes that a hook, helper or status line runs a Python module with -m, which a
  base merge or an edited import could change
ccVersion: 2.1.334
-->
a Claude Code hook, helper or status line runs a Python module with -m, past every permission mode. My edit tools leave that module alone, and I won't take in a push to this branch that changes it, but a merge of the base branch can change it. An edit or any merge could still change a file it imports, or add, in the folder the hook runs in, a file named like something it imports
