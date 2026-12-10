<!--
name: 'Tool Result: Attached Machine Refused Call (Windows Registry Unreadable)'
description: >-
  Tool result returned to a cloud session when the attached Windows machine
  could not read organization settings from the registry.
ccVersion: 2.1.340
-->
 refused this call and nothing ran: it could not check the Windows registry for an organization's settings, so it can't tell which protections they need. Tell the user, who can restart Claude there. If registry tools are blocked on that computer, only its administrator can change that. Don't retry it, and don't do the same thing another way.
