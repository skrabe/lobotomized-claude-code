<!--
name: CLAUDE_CONFIG_DIR relative path note
description: >-
  Suffix explaining that an empty or relative CLAUDE_CONFIG_DIR widened the
  protected-folder check.
ccVersion: 2.1.340
-->
 CLAUDE_CONFIG_DIR is relative here, so the config directory is worked out from each of three folders: the current one, the one where Claude Code was started and the home folder. That may be the only reason this path counts. Unset CLAUDE_CONFIG_DIR or set it to an absolute path to avoid that.
