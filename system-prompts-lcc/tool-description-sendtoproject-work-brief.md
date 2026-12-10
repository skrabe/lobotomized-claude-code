<!--
name: 'Tool Description: SendToProject work brief'
description: >-
  Describes sending an approved session brief to a new or existing Claude
  Project, saving it to memory and posting a setup card without starting threads
ccVersion: 2.1.340
-->
 (with a line in MEMORY.md), posts it as the project’s setup card, and tells the project this session’s Remote Control id, so its coordinator can read the session when it needs detail. It starts no thread: the setup card lists the brief’s threads and the user starts each one there. It needs Remote Control on for this session and refuses without it.
Creating or looking up the project is the only step that can fail the whole call; a later step that fails comes back as a note next to the project link, so relay the notes to the user.

The inputs. `proposal` is the brief in the shape /send-to-project describes (the same object the coordinator’s propose_project_setup takes), with nothing in it you would not want stored or posted: no secrets, tokens or credentials, and identifiers copied exactly from where you read them. The pane shows the user this object as you pass it, so pass the finished brief, never a draft with placeholders. If the user declines the pane, nothing was created or sent: when the rejection carries what they want changed, revise and call again with the whole revised brief; on a bare decline, stop (once they have said what they want, they run /send-to-project again). After a call that went through, do not call again in this run. That would create a second project or post the setup card twice. `project_id` is for a run that sends to an existing project: pass the id the command gave you unchanged, keep `project_name` as a plain label, leave `proposal.name`, `proposal.icon`, `proposal.color` and `proposal.instructions` out, and set `attach_git_remote` to false.
