# lobotomized-claude-code

Shorter system prompts and tool descriptions for Claude Code. [tweakcc-fixed](https://github.com/skrabe/tweakcc-fixed) bakes them into the installed Claude Code program. This repo is public and other people install from `main`.

## Goal

A coding agent that spends as few tokens as possible on instructions and works as well as the model can. Claude Code gives every model the same long prompt, much of it written for older models. Current models do worse with repeated caution, capitals and nagging, and they know how to program.

There is no target percentage. Cut what doesn't earn its tokens and keep what does.

## Deciding what stays

For each claim in a prompt, ask in this order:

1. **Would the model do this anyway, or find it out by looking?** Cut it. That covers programming advice, "be thorough", "double-check", "read before editing", encouragement, and explanations of why a rule is good.
2. **Does another prompt in the same request already say it?** Keep it once, in the place that owns it. Check with a captured request, not by filename.
3. **Is it caution that names no action?** Cut it. A real gate names the action and the reason, and has its exception in the same sentence.
4. **Is it a fact the model would get wrong without it?** Keep the fact and shorten the sentence around it. Facts are parameters, limits, defaults, paths, commands, exact error text, output formats, ordering that matters, and what a tool does not return.

**Facts must survive; wording is free.** Rewrite any sentence, including ones with numbers, lists or "never" in them, as long as every fact is still there and still true. The exceptions are strings that code reads: tags such as `<pasted_content>`, output sentinels such as `<block>yes`, text matched by `startsWith` or `includes`, and the phrases listed under "Traps".

**Loaded every session or only when used?** Text in the system prompt, the tool list and skill descriptions is paid for in every request, so cut it hardest. Bundled skills, `data-*` references, error messages and deferred tools cost nothing until something reads them, and then they are the only copy. Shorten those only when they are bloated, and never empty one because the feature is rarely used.

An empty body removes a prompt completely. Use it when nothing in the prompt survives the questions above.

## Writing for current models

The evidence is in `~/dev/anthropic-reference/`: read section 7 of `Opus-5.6-Card-Digest.md` before editing (section 5 has the cuts, keeps and additions behind it). `Fable-5.2-Card-Digest.md` covers the other model that reads this text. Anthropic's own guides are linked there; fetch them again when a new model ships.

- Say it once, at normal volume, in full sentences.
- State the goal and what counts as done. Leave the steps to the model unless only one order is safe.
- **Leave the solution open.** A model told to always use one method, tool or pattern stops looking for a better one. Give the constraint and its reason, and write "always" or "never" about a method only when nothing else has been shown to work. Approval gates, limits and formats are constraints, not solutions, so they stay firm.
- Opus 5.6 is too cautious and treats notes, other agents and its own old plans as orders. Say whose word counts, and name the few actions that need a yes.
- It follows style rules literally, so don't write any ("be concise", word limits). Say who reads the text and what they need first.
- Fable 5.2 stops early, so the finish-the-work text stays.
- Don't ask any model to write out its reasoning.

## Files

- `system-prompts-lcc/<id>.md`: a comment header (`name`, `description`, `ccVersion`) followed by the replacement text. A prompt without a file is stock. The model gets exactly what the file says: don't escape backticks or backslashes. Write `\${` for a literal `${`, and `\\${NAME}` for a backslash in front of a slot.
- `system-prompts-lcc/inline-*.md`: replacements found by an anchor instead of an ID. Edit only around the `${...}` parts.
- `system-prompts-lcc/baselines.json`: the original text of every overridden prompt. `pieces` are its fragments and `identifierMap` names its `${...}` slots. `unmodifiedClaims` lists stock prompts that share a fragment.
- `reviewed-skips.json`: new stock text that was looked at and left alone.
- `system-reminders/`: overrides for the few reminders that can be replaced as a whole. Edit any other reminder through the text it is built from, as a normal prompt file.

`~/.tweakcc/system-prompts` links to `system-prompts-lcc`. One set serves every model; Claude Code picks the model-specific fragments. Personal text belongs in an overlay folder (`settings.overlayDirs`), never here.

## Checking an edit

1. **It takes effect.** `--validate-system-prompts` must report every edit as effective. Fix or delete the ones it names: a file that does nothing hides that the original text is still being sent, and can switch off a good edit of the same text.
2. **It reads well.** Bake a copy, capture a request with `tools/turnProbe.mjs` in tweakcc-fixed, and read the whole prompt from top to bottom. Claude Code builds sentences from fragments, so a good fragment can still produce "use Editand publish". Capture each model and permission mode the text reaches.
3. **No fact went missing.** After a batch, run `tools/checkFactCoverage.mjs`. It lists exact names that no longer appear anywhere. When a whole family is edited at once, "another file covers it" may stop being true, so trust the script over your notes.
4. **It works.** After a large cut, compare stock and patched on a few real tasks.

## Traps

- **Keep every `${...}` slot, unchanged and in order.** Then the edit is written into the program and works wherever the text appears. An edit that drops or moves a slot can only be made by the local proxy, which sees the system prompt and the tool definitions, not messages or tool results, and it is refused when a short fragment next to that slot could match in the wrong place.
- **A fragment used in two places can't be changed for one of them** ("shared AOT string-pool entry"). Reword the fragments around it so the sentence still works.
- **Deleting an edit is more than deleting the file.** Use the `revert` action of `tools/mergeWaveOutput.mjs` in tweakcc-fixed, which also protects the fragments the original shares with other edits.
- **Emptying one item of a list leaves a bare dash.** Give it a useful line instead.
- **A prompt sent before the dynamic boundary can't be empty.** Every request would fail with a 400.
- **Some Artifact phrases are rewritten by Claude Code while it runs**, and a missing one stops the main loop with "a lifted paragraph lacks a spelling it rewrites". Keep: "clearer than terminal text", "exists only in terminal scrollback or in a local file", "gives the answer in the terminal and", "to that connector instead of publishing an artifact", "apps, sites, dashboards and games, and whenever", "to a file (via Write/Edit) and calls", "a dashboard's numbers".
- **Searching the binary proves nothing.** Replaced text stays in the file. Use `tools/lib/aotInventory.mjs` or a captured request.

## After a Claude Code release

Follow `.claude/skills/showtime-skrabe/SKILL.md` in tweakcc-fixed. For each changed prompt, read what Anthropic changed before touching the override. If the override would now equal the stock text, or differ only by a few characters, revert it. Workers write patch files and never edit `baselines.json` directly.

Commit messages here are public: say what changed in one line, without prompt excerpts, internal names or the story of the work.
