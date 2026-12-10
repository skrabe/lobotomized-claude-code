<!--
name: 'Tool Result: Attached Machine Refused Call (Windows Org Hook Unsupported)'
description: >-
  Tool result returned to a cloud session when the attached Windows machine
  cannot reliably run an organization tool or shell hook.
ccVersion: 2.1.340
-->
 refused this call and nothing ran: the organization's settings have a hook on this tool or on a shell, and Windows can't run such hooks reliably for cloud sessions yet. Tell the user, who can ask their administrator. Don't retry it, and don't do the same thing another way.
