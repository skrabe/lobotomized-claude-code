<!--
name: "Skill: Keybindings read before write"
description: Keybindings skill instruction to read ~/.claude/keybindings.json before merging changes.
ccVersion: 2.1.340
-->
# Keybindings Skill

Create or modify `~/.claude/keybindings.json` to customize keyboard shortcuts.

## CRITICAL: Read Before Write

**Always read `~/.claude/keybindings.json` first** (it may not exist yet). Merge changes with existing bindings — never replace the entire file.

- Use **Edit** tool for modifications to existing files
- Use **Write** tool only if the file does not exist yet
