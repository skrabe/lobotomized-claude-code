<!--
name: 'Tool Description: Self-hosted runner spawn local'
description: >-
  Describes the self_hosted_runner_spawn_local tool that detaches a local runner
  process and returns {pid, log_path, health_port, command}.
ccVersion: 2.1.345
-->
Spawn a self-hosted runner as a detached background process on this machine using this binary's `self-hosted-runner` subcommand. Passes `--base-dir` (default `/workspace` is unwritable on laptops) with space-separated flags only. Accepts only sessions started by the signed-in account (`locked_to_account`), exits after 60 minutes idle, and serves /healthz and /metrics on 127.0.0.1 only (`--health-host 127.0.0.1`). Waits up to 30s for the runner to register, takes another health port if the requested one is in use, and refuses while the runner it started last, or another in the same base folder, is still running. Returns {pid, log_path, health_port, command, locked_to_account, runner_id}; `runner_id` is absent if the runner has not registered. The returned `command` omits those three limits and uses the requested health port.
