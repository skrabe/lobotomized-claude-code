<!--
name: 'Tool Result: PowerShell shell stopped waiting'
description: >-
  Output printed by a waiting PowerShell that gave up before the command was
  handed over, telling Claude the command did not run.
ccVersion: 2.1.340
-->
[IO.File]::Delete($__claudeCode.Path + '.starting') } catch { 'This command did not run. The shell stopped waiting. Run it again.'; exit 126 }
