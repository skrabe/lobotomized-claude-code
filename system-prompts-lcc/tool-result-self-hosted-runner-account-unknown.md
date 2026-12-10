<!--
name: 'Tool Result: self-hosted runner spawn failed — unknown Claude account'
description: >-
  Tool-result error from self-hosted runner spawn tool explaining it could not
  determine which Claude account to lock the runner to and showing manual
  command.
ccVersion: 2.1.340
-->
No runner was started: setup can't tell which Claude account to lock it to. If you are not signed in, run `claude auth login`, then run setup again. Otherwise start one by hand: `claude self-hosted-runner --environment-secret-file <key file> --base-dir <folder> --lock-to-account <your email>`. Without the lock it runs any colleague's session as your user on this machine.
