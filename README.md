<p align="center">
  <img src="./assets/banner.png" alt="lobotomized-claude-code" width="420">
</p>

# lobotomized-claude-code

Shorter system prompts and tool descriptions for Claude Code. Applied with [tweakcc-fixed](https://github.com/skrabe/tweakcc-fixed).

Targets Claude Code 2.1.340 (Bun AOT) with lean override-only baselines (`system-prompts-lcc/baselines.json`).

[Install](#install) · [Files](#files) · [Editing](#editing)

## What changes

- Shorter Agent, Skill, shell and scheduling instructions.
- Fewer repeated cautions, completion nags and offers to use unrelated features.
- Tool arguments, result formats and instructions for optional features stay documented.
- Reference fixes for batch results, tool examples and context limits.

The shared set contains only real overrides (`1,002` catalogued prompt overrides + `23` `inline-*.md` files) plus a self-contained `baselines.json` carrying baselines and platform-scoped multi-consumer claims. Untouched stock prompts have no `.md` file.

## Install

For a fresh setup where `~/.tweakcc/system-prompts` and `system-reminders` don't already exist:

```sh
(
  set -e
  test ! -e ~/.tweakcc/system-prompts
  test ! -e ~/.tweakcc/system-reminders
  git clone https://github.com/skrabe/lobotomized-claude-code ~/.tweakcc/lobotomized-claude-code
  ln -s ~/.tweakcc/lobotomized-claude-code/system-prompts-lcc ~/.tweakcc/system-prompts
  ln -s ~/.tweakcc/lobotomized-claude-code/system-reminders ~/.tweakcc/system-reminders
  pnpm dlx tweakcc-fixed@latest --apply
)
```

If either path already contains your overrides, merge the files you want to keep before replacing it with a symlink. The setup above stops instead of deleting existing directories.

Restart Claude Code into a fresh session after applying. Run `--apply` again after Claude Code updates; `--restore` restores the original binary.

## Files

| Path                                           | Purpose                                                                      |
| ---------------------------------------------- | ---------------------------------------------------------------------------- |
| [`system-prompts-lcc/`](system-prompts-lcc/)   | Active prompt overrides, `inline-*.md`, and self-contained `baselines.json`  |
| [`system-reminders/`](system-reminders/)       | Dynamic reminders injected during a session                                  |
| [`reviewed-skips.json`](reviewed-skips.json)   | Context-scoped skip ledger for bump triage                                   |
| [`CLAUDE.md`](CLAUDE.md)                       | Editing rules and variable checks                                            |

One shared folder serves both models. Claude Code selects their model-specific fragments. Native routing is the default: `settings.misc.autonomousOperationAllModels` is `false`.

## Editing

Each Markdown file has an HTML-comment header followed by its replacement text. An empty body suppresses that fragment. Keep `ccVersion` and `${VAR}` bindings valid for the installed version; [CLAUDE.md](CLAUDE.md) explains the checks.

Validate before applying your edits:

```sh
pnpm dlx tweakcc-fixed@latest --validate-system-prompts
pnpm dlx tweakcc-fixed@latest --apply
```

## License

Derivative overrides of Claude Code's prompts, © Anthropic. Unaffiliated with Anthropic. MIT.
