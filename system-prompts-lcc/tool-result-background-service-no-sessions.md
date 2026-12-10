<!--
name: 'Tool Result: Background service without sessions'
description: Reports the control socket failed to start and how to check the cause
ccVersion: 2.1.340
-->
the background service on this machine is running without background sessions — its control socket failed to start. Check the cause with 'claude daemon status' (daemon.log), then restart the service (launchctl/systemctl, or reboot).
