<!--
name: 'Skill: Claude Code Doctor'
description: >-
  Bundled /doctor skill — health-checks the user's Claude Code setup from local
  data only (installation and settings integrity, unused skills/MCP
  servers/plugins, CLAUDE.md dedup and trimming, slow hooks, context-heavy
  extensions, version currency, auto mode, frequently-denied read-only
  commands), then proposes fixes behind a confirm gate. Injected only when the
  skill is invoked.
ccVersion: 2.1.340
-->
# Claude Code Doctor

Health-check my Claude Code setup and fix what's wrong: diagnose installation health (what the `claude doctor` terminal diagnostics cover), find extensions that cost context but never get used, deduplicate my LOCAL memory files against checked-in ones, trim checked-in CLAUDE.md files down to what a session can't derive on its own, migrate the always-loaded guidance that survives to lazy loading, flag slow hooks, verify my installed version is current, make auto mode my default permission mode, and pre-approve the read-only commands I keep getting denied on.

## Ground rules

- **Propose, then confirm, then apply — and recommend, don't just offer.** Run every check read-only first, saying what you find as you go, then present the full report. Then confirm in at most TWO questions — never a question per check and never a long multi-select over every group. (1) ONE consolidated cleanup AskUserQuestion covering checks 
