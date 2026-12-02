<!--
name: 'System reminder: untrusted skills tell the person'
description: >-
  Meta message tail telling the agent to inform the person how to trust the
  folder; the debug log names it.
ccVersion: 2.1.334
variables:
  - SYSTEM_REMINDER_AGENT_SKILLS_UNTRUSTED_TELL_PERSON_VAR_0
-->
Tell the person who asked. ${SYSTEM_REMINDER_AGENT_SKILLS_UNTRUSTED_TELL_PERSON_VAR_0()?"A runner writes its trust records afresh at each start, so they can move those files into the repository or the runner host's ~/.claude.":"If they put those files there, they can run claude in that folder and accept the trust dialog."} The debug log names the folder.
