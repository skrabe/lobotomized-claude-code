<p align="center">
  <img src="./assets/banner.png" alt="lobotomized-claude-code" width="420">
</p>

# lobotomized-claude-code

Shorter system prompts and tool descriptions for Claude Code. Applied with [tweakcc-fixed](https://github.com/skrabe/tweakcc-fixed).

Current for Claude Code 2.1.355. On that version, a new Opus 5.6 session sends about a third less instruction text than stock, before your own files and skills.

[Install](#install) · [Files](#files) · [Editing](#editing)

## What changes

- Shorter system prompt, tool descriptions and built-in skill descriptions.
- Clear rules for what the agent may do without asking, instead of general caution.
- Fewer repeated cautions, completion nags and offers to use unrelated features.
- Tool arguments, result formats and instructions for optional features stay documented.
- Reference fixes for batch results, tool examples and context limits.

The set holds only real overrides plus `baselines.json`, which has the original text each one replaces. Prompts without a file stay stock.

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

One folder serves every model. Claude Code selects the model-specific fragments. Native routing is the default: `settings.misc.autonomousOperationAllModels` is `false`.

## Editing

Each Markdown file has an HTML-comment header followed by its replacement text. An empty body suppresses that fragment. Keep `ccVersion` and `${VAR}` bindings valid for the installed version; [CLAUDE.md](CLAUDE.md) explains how to decide what to cut and how to check an edit.

Validate before applying your edits:

```sh
pnpm dlx tweakcc-fixed@latest --validate-system-prompts
pnpm dlx tweakcc-fixed@latest --apply
```

## License

Derivative overrides of Claude Code's prompts, © Anthropic. Unaffiliated with Anthropic. MIT.
