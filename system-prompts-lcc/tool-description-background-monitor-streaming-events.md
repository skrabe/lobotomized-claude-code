<!--
name: 'Tool Description: Background monitor (streaming events)'
description: >-
  Describes the background monitor tool that streams stdout events from
  long-running scripts as chat notifications, with guidelines on script quality,
  output volume, and selective filtering
ccVersion: 2.1.355
variables:
  - IS_DISKLESS_SESSION_FN
  - DISKLESS_MONITOR_LIFETIME_NOTE
  - CAN_BACKGROUND_AGENT_KEEP_SESSION_ALIVE_FN
  - BASH_TOOL_NAME
  - DOES_MONITOR_OUTLIVE_REPLY_FN
  - OUTLIVING_MONITOR_LIFETIME_NOTE
  - DOES_SESSION_STOP_AFTER_REPLY_FN
  - STOPPING_SESSION_MONITOR_LIFETIME_NOTE
  - SINGLE_NOTIFICATION_GUIDANCE_BLOCK
  - MONITOR_TOOL_NAME
  - IS_MONITOR_EXPIRY_ENABLED_FN
  - CAN_YIELD
  - YIELD_TOOL_NAME
  - SINGLE_NOTIFICATION_COMMAND_NOTE
  - MONITOR_TIMEOUT_GUIDANCE_FN
-->
Start a background monitor that streams stdout events from a long-running script. Each stdout line is an event that arrives as a chat notification while you keep working; events arrive on their own schedule and are not user replies, even if one lands while you await an answer.${IS_DISKLESS_SESSION_FN()?` ${DISKLESS_MONITOR_LIFETIME_NOTE}${CAN_BACKGROUND_AGENT_KEEP_SESSION_ALIVE_FN()?` A wait that has an end can instead go on past your reply in a background agent that waits with foreground ${BASH_TOOL_NAME} commands (if you are a background agent, wait that way here).`:""}`:DOES_MONITOR_OUTLIVE_REPLY_FN()?` ${OUTLIVING_MONITOR_LIFETIME_NOTE}`:DOES_SESSION_STOP_AFTER_REPLY_FN()?` ${STOPPING_SESSION_MONITOR_LIFETIME_NOTE} ${CAN_BACKGROUND_AGENT_KEEP_SESSION_ALIVE_FN()?`To wait past your reply, have a background agent wait with foreground ${BASH_TOOL_NAME} commands, or tell the user what to check and when.`:"For anything longer, tell the user what to check and when."}`:""}

Pick by how many notifications you need:
${SINGLE_NOTIFICATION_GUIDANCE_BLOCK}
${IS_DISKLESS_SESSION_FN()||DOES_SESSION_STOP_AFTER_REPLY_FN()?`- **One per occurrence, while you work on this turn** ("show each ERROR line in the dev server's log while you try the change") → ${MONITOR_TOOL_NAME} with an unbounded command (\`tail -f\`, \`inotifywait -m\`, \`while true\`).
- **One per occurrence, until a known end, while you work on this turn** ("show each test file's result as the suite you just started runs, stop when it ends") → ${MONITOR_TOOL_NAME} with a command that emits lines and then exits.`:`- **One per occurrence, ${IS_MONITOR_EXPIRY_ENABLED_FN()?"until the monitor expires (re-arm to continue)":"indefinitely"}** ("tell me every time an ERROR line appears") → Monitor with an unbounded command (\`tail -f\`, \`inotifywait -m\`, \`while true\`).
- **One per occurrence, until a known end** ("emit each CI step result, stop when the run completes") → Monitor with a command that emits lines and then exits.`}

The watch ends when the script exits.${CAN_YIELD?` ${MONITOR_TOOL_NAME} tells you when something happens; ${YIELD_TOOL_NAME} is how you wait for it.`:""}

  # One event per matching line
  tail -f /var/log/app.log | grep --line-buffered "ERROR"

  # One event per finished CI check, then exit
  prev=""
  while true; do
    s=$(gh pr checks 123 --json name,bucket --jq '.[] | "\\(.name): \\(.bucket)"' | sort)
    cur=$(grep -v ': pending$' <<<"$s")
    comm -13 <(echo "$prev") <(echo "$cur")
    prev=$cur
    [ -n "$s" ] && [ "$s" = "$cur" ] && break
    sleep 30
  done

For a single notification, don't use a command that never exits: the monitor stays armed after the event, so ${SINGLE_NOTIFICATION_COMMAND_NOTE}. \`tail -f log | grep -m 1 ...\` has the same problem once the log goes quiet.

- Every stage of a pipe must flush per line (\`grep --line-buffered\`, \`awk\` with \`fflush()\`); \`head\` can't.
- In a poll loop, keep one failed request from ending the script (\`|| true\`). Poll remote APIs every 30 seconds or more, local checks every 0.5 to 1.
- Only stdout notifies. Add \`2>&1\` for a command you run directly.
- Match every way the job can end, not only success: a filter for the success line stays silent through a crash, and silence looks like "still running". Example: \`grep -E --line-buffered "elapsed_steps=|Traceback|Error|FAILED|Killed|OOM"\`.
- Each line becomes a message in this conversation, so print only lines you would act on. A monitor that prints too much is stopped. Lines within 200ms arrive together.
- \`description\` appears in every notification, so make it specific ("errors in deploy.log").

The script runs in the same shell environment as Bash. Exit ends the watch (exit code reported). ${MONITOR_TIMEOUT_GUIDANCE_FN()} Use TaskStop to cancel early.
