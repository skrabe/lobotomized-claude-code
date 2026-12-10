<!--
name: 'Tool Description: EnterWorktree'
description: Tool description for the EnterWorktree tool.
ccVersion: 2.1.340
variables:
  - IS_WORKING_COPY_ISOLATION
  - IS_MODULE_ISOLATION
-->

Create an isolated ${IS_WORKING_COPY_ISOLATION?"working copy":"git worktree"} and switch the session into it. Use only when explicitly instructed to work in a worktree — either the user says "worktree" (start/create/use a worktree) or CLAUDE.md / memory directs it. For branch switching, use ${IS_WORKING_COPY_ISOLATION?"version control":"git"} commands instead; for feature/bugfix work, use ${IS_WORKING_COPY_ISOLATION?"the normal":"normal git"} workflow.

## Requirements

${IS_WORKING_COPY_ISOLATION?"":`- ${IS_MODULE_ISOLATION?"To create a new worktree, must":"Must"} be in a git repository, OR have WorktreeCreate/WorktreeRemove hooks configured in settings.json
`}- Creating a new worktree (\`name\`) requires not already being in one; switching to an existing worktree (\`path\`) works from anywhere, including from within another worktree.

## Behavior

${IS_WORKING_COPY_ISOLATION?"- Creates a working copy with the project's version control; the result gives its path. What it starts from is governed by the `worktree.baseRef` setting: `fresh` (default) is the latest mainline; `head` is what the current directory has now":"- In a git repository: creates a new git worktree inside `.claude/worktrees/` on a new branch. The base ref is governed by the `worktree.baseRef` setting: `fresh` (default) branches from origin/<default-branch>; `head` branches from your current local HEAD\n- Outside a git repository: delegates to WorktreeCreate/WorktreeRemove hooks for VCS-agnostic isolation"}
- Switches the session's working directory to the new worktree. Use ExitWorktree to leave mid-session; on session exit while still inside, the user is prompted to keep or remove it.
- Pass \`path\` instead of \`name\` to enter a ${IS_MODULE_ISOLATION?"worktree that already exists. The path must be a working copy that the project's version control lists for the current repository, or, on first entry from the launch directory of a multi-repo workspace, a git worktree of a repository nested inside it; any other is rejected.":`${IS_WORKING_COPY_ISOLATION?"git ":""}worktree that already exists (e.g., one you just created with \`git worktree add\`). On first entry from the launch directory, the path must appear in \`git worktree list\` for the repository that owns it — the current repository or, in a multi-repo workspace, a repository nested inside it; paths registered by neither are rejected.`} ExitWorktree will not remove a worktree entered this way; use \`action: "keep"\` to return to the original directory.
- Switching with \`path\` also works from an active worktree (the previous worktree stays on disk untouched; only the new one is tracked for exit cleanup) or from a pinned agent (affects only that agent, not the parent session). In both cases ${IS_MODULE_ISOLATION?"a git worktree must lie":"the target must be a worktree"} under \`.claude/worktrees/\` of the same repository. After another switch, previously visited worktrees are no longer writable — re-issue EnterWorktree with \`path\` before writing in one again.

## Parameters

- \`name\` (optional): name for a new worktree; random if neither \`name\` nor \`path\` is given.
- \`path\` (optional): path to an existing registered worktree (current repo or, on first entry from the launch directory, a nested repo). Mutually exclusive with \`name\`.
