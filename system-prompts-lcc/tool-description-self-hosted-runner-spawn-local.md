<!--
name: 'Tool Description: Self-hosted runner spawn local'
description: >-
  Describes the self_hosted_runner_spawn_local tool that detaches a local runner
  process and returns {pid, log_path, health_port, command}.
ccVersion: 2.1.340
-->
Spawn a self-hosted runner as a detached background process on this machine using this binary's `self-hosted-runner` subcommand. Passes `--base-dir` (default `/workspace` is unwritable on laptops) with space-separated flags only. Accepts only sessions started by the signed-in account (`locked_to_account`) and exits after 60 minutes idle; returned `command` omits those two limits.
