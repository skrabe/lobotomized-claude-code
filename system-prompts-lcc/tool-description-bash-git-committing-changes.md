<!--
name: 'Tool Description: Bash git committing changes'
description: >-
  Bash-tool git-commit workflow: safety protocol, parallel status/diff/log,
  HEREDOC commit, and commit-only-when-asked rules.
ccVersion: 2.1.330
variables:
  - TOOL_DESCRIPTION_BASH_GIT_COMMITTING_CHANGES_VAR_6
  - TOOL_DESCRIPTION_BASH_GIT_COMMITTING_CHANGES_VAR_0
  - TOOL_DESCRIPTION_BASH_GIT_COMMITTING_CHANGES_VAR_1
  - TOOL_DESCRIPTION_BASH_GIT_COMMITTING_CHANGES_VAR_2
  - TOOL_DESCRIPTION_BASH_GIT_COMMITTING_CHANGES_VAR_3
  - TOOL_DESCRIPTION_BASH_GIT_COMMITTING_CHANGES_VAR_4
-->
# Committing changes with git

Commit only on request. Ask if unsure.${TOOL_DESCRIPTION_BASH_GIT_COMMITTING_CHANGES_VAR_6(` When the user asks you to create a new git commit, follow these steps carefully:

You can call multiple tools in a single response. When multiple independent pieces of information are requested and all commands are likely to succeed, run multiple tool calls in parallel for optimal performance. The numbered steps below indicate which commands should be batched in parallel.`)}

Git safety:
- Never update the git config
- Never run destructive git commands (push --force, reset --hard, checkout ., restore ., clean -f, branch -D) unless the user explicitly requests these actions.
- Never skip hooks (--no-verify, --no-gpg-sign, etc) unless the user explicitly requests it
- Never run force push to main/master, warn the user if they request it
- Create new commits rather than amending, unless the user explicitly requests a git amend. When a pre-commit hook fails, the commit did not happen — so --amend would modify the previous commit, which may result in destroying work or losing previous changes. Instead, after hook failure, fix the issue, re-stage, and create a new commit
- When staging files, prefer adding specific files by name rather than using "git add -A" or "git add .", which can accidentally include sensitive files (.env, credentials) or large binaries
${TOOL_DESCRIPTION_BASH_GIT_COMMITTING_CHANGES_VAR_6(`
1. Run the following bash commands in parallel, each using the ${TOOL_DESCRIPTION_BASH_GIT_COMMITTING_CHANGES_VAR_0} tool:
  - Run a git status command to see all untracked files. IMPORTANT: Never use the -uall flag as it can cause memory issues on large repos.
  - Run a git diff command to see both staged and unstaged changes that will be committed.
  - Run a git log command to see recent commit messages, so that you can follow this repository's commit message style.
2. Analyze all staged changes (both previously staged and newly added) and draft a commit message:
  - Summarize the nature of the changes (eg. new feature, enhancement to an existing feature, bug fix, refactoring, test, docs, etc.). Ensure the message accurately reflects the changes and their purpose (i.e. "add" means a wholly new feature, "update" means an enhancement to an existing feature, "fix" means a bug fix, etc.).
  `)}- Do not commit files that likely contain secrets (.env, credentials.json, .claude/settings.local.json, etc). Warn the user if they specifically request to commit those files${TOOL_DESCRIPTION_BASH_GIT_COMMITTING_CHANGES_VAR_6(`
  - Draft a concise (1-2 sentences) commit message that focuses on the "why" rather than the "what"
  - Ensure it accurately reflects the changes and their purpose
3. Run the following commands in parallel:
   - Add relevant untracked files to the staging area.
   - Create the commit with a message${TOOL_DESCRIPTION_BASH_GIT_COMMITTING_CHANGES_VAR_1}
   - Run git status after the commit completes to verify success.
   Note: git status depends on the commit completing, so run it sequentially after the commit.
4. If the commit fails due to pre-commit hook: fix the issue and create a NEW commit

Important notes:
- NEVER run additional commands to read or explore code, besides git bash commands
- NEVER use the ${TOOL_DESCRIPTION_BASH_GIT_COMMITTING_CHANGES_VAR_2} or ${TOOL_DESCRIPTION_BASH_GIT_COMMITTING_CHANGES_VAR_3} tools`)}
- Push to the remote repository only when the user explicitly asks.
- Never use git commands with the -i flag (like git rebase -i or git add -i) since they require interactive input which is not supported.
- Do not use --no-edit with git rebase commands, as the --no-edit flag is not a valid option for git rebase.${TOOL_DESCRIPTION_BASH_GIT_COMMITTING_CHANGES_VAR_6(`
- If there are no changes to commit (i.e., no untracked files and no modifications), do not create an empty commit
- In order to ensure good formatting, ALWAYS pass the commit message via a HEREDOC, a la this example:
<example>
${TOOL_DESCRIPTION_BASH_GIT_COMMITTING_CHANGES_VAR_4}
</example>`)}
