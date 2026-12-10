<!--
name: 'Tool Result: Windows remote command cancellation tasklist/taskkill guidance'
description: >-
  Guidance returned to the model on using tasklist and taskkill -PID -T -F (not
  Git Bash PIDs) and asking the person to check Task Manager if uncertain.
ccVersion: 2.1.340
-->
. tasklist lists what is running, and taskkill -PID 1234 -T -F ends the process it lists as 1234 and the programs that one started; the numbers Git Bash gives ($!, ps) are not those. A name alone does not show who started a program: end one only when you can tell that this command did, and otherwise tell the person to check Task Manager.
