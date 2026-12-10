# Working in this repo

You're a coding agent invoked in this repo. Read this first. It explains what we're trying to do, where the moving parts live, and the verification rules that prevent the most common breakages.

## What this is

`lobotomized-claude-code` is a set of system-prompt overrides for [Claude Code](https://claude.com/claude-code). Each `.md` replaces one of CC's built-in prompt fragments. A separate tool ([`tweakcc-fixed`](https://github.com/skrabe/tweakcc-fixed), see below) reads these files and patches the user's installed CC binary in place.

One set is maintained: `system-prompts-lcc`, which `~/.tweakcc/system-prompts` symlinks to. It is **override-only**: only modified `.md` overrides (`~1,002`), `inline-*.md` (`23`), and a colocated self-contained `baselines.json` (`tweakcc-aot-baselines-v1`, carrying exact baselines + platform-scoped `unmodifiedClaims`) live in `system-prompts-lcc/`. Untouched stock prompts have no `.md` file; `tweakcc-fixed` skips pristine-stub sync whenever `baselines.json` is present. `reviewed-skips.json` at the repo root tracks reviewed non-bloat candidates (scoped by observed context so wire-visible text reopens automatically). It serves every model in the install — Fable 5.2 plans and Opus 5.5 executes against the same patched text in one fable-plan session, and subagents share it too. Claude Code already routes model-specific sections itself (e.g. `delivering-work-at-full-scope` and `writing-for-the-user` render for Fable 5.1 only; see the wire capture before trimming a section, since a section a model never receives is not evidence for or against a cut). The per-model `opus-5` and `fable-5-1` sets were merged on 2026-09-22 (git history keeps them). `system-reminders/` is the shared reminder folder. Resolve the set with `readlink ~/.tweakcc/system-prompts` rather than naming it in a procedure.

## What we're trying to achieve

**The goal of this repo is to remove useless shit and dumb guardrails so we have a clean agentic coding harness.** CC ships every model the same prompt-by-volume that worked for older Claudes. Current models follow instructions more literally, overtrigger on CAPS, don't need anti-laziness scaffolding, and get actively worse from safety theater that wasn't load-bearing in the first place. We strip the bulk and rewrite the load-bearing fragments in a register the model behaves better under.

**Every cut must hold for both served models.** Ground edits in the page-cited Opus 5.5 and Fable 5.2 digests under `~/dev/anthropic-reference/` (the Fable 5.1 digest stays for the 5.1 branch), their current prompting guides, and the deployed harness. A system-card result measures the tested model and scaffold; it does not establish that removing an instruction is safe. A default documented for one model is not coverage for the other. Check progress-update transport before diagnosing silence, and preserve useful structure and completion guidance.

Measure savings against the current stock version, separately for the catalogue and actual rendered requests. There is no percentage quota. Keep useful unique instructions even when that makes a prompt longer; remove text only when its function is redundant, obsolete or demonstrably counterproductive.

### The decision rule (read this every time)

**For each claim, identify its function and when it reaches the model.** Remove duplication only when a deployed sibling conveys the same function whenever this prompt renders. Treat model-default coverage as a hypothesis to check on the served models. An unused conditional feature is not a reason to remove its instructions. Keep unique contracts; suppress an entire fragment only when no useful function remains and its parser/cache role allows suppression.

**Many prompts will get fully wiped. That is expected, not a failure mode.** "Wipe vs trim" is not a stylistic preference — the outcome falls out of the per-claim checks. A prompt where every claim is duplicated/default/useless goes to zero. A prompt with one unique signal becomes a one-sentence override. There is no bias toward keeping content — there is a bias toward keeping *unique* content.

The earlier "trim, don't wipe" framing came from one specific incident — `system-prompt-action-safety-and-truthful-reporting` had genuinely unique "report outcomes faithfully if tests fail" content that got wiped instead of preserved. The lesson there was about preserving unique signals, not about preferring trim over wipe. Many prompts have zero unique signals; those go to zero.

### Three valid outcomes (no preference order — outcome falls out of the checks)

- **No override** (file absent, or override identical to pristine): the stock prompt already conveys the needed behavior and requires no change.
- **Trimmed override**: some claims are unique-and-load-bearing, others are duplicated/default — keep the uniques, cut the duplicates.
- **Full-wiped override** (empty body): every claim is duplicated/default/useless — we override with empty content to suppress the pristine entirely. Used when pristine **actively gets in the way of an always-on turn** (anti-laziness theater Anthropic ships, sibling-duplicated scaffolding). Empty body = file present, frontmatter with `ccVersion:`, zero body content.

**"The user doesn't use this feature" is a wipe reason ONLY for an unconditional prompt.** A conditionally-loaded prompt — a bundled skill file, a `data-*` reference, a tool result — costs nothing until the moment something reads it, and at that moment it is the only copy of what it says. There is no token to save by wiping it, and a wipe converts "niche" into "unavailable". **Trim it: keep the facts that cannot be inferred (headers, limits, reserved names, exact error strings, event shapes), cut the tutorial prose and the SDK examples.** User directive, 2026-08-15, overturning the earlier blanket precedent that named `data-managed-agents-*` here — that family is conditionally loaded, so the family-wide wipe was wrong on its own terms. `data-managed-agents-multiagent-sessions` is now a 15.1 KB trim of a 25.9 KB pristine (measured against CC 2.1.237). `data-managed-agents-scheduled-deployments` is **not** a trim and never was — its 8,363-character body is byte-identical to 2.1.235 pristine, i.e. an untouched stub that happens to be 8.6 KB. Read a file before citing it as precedent for having been trimmed. **Resolved 2026-08-20 — the family is NOT wiped.** The parked wording above ('stays wiped until someone reads one') contradicted the directive it was appended to, and a queue that waits for someone to volunteer is a queue that never moves; the older sentence kept winning because it read as settled policy. Skrabe's ruling: *"my statement on niche stuff stays. they should exist, and be trimmed only if needed."* So every `data-managed-agents-*` and `agent-prompt-managed-agents-*` file EXISTS with content — all nine remaining ones were restored to pristine on CC 2.1.237 — and a trim is applied per file only where that file's own content warrants one, never as a family policy. **Existence is the default; the trim is the exception that has to be earned by reading the file.** This generalises: for any conditionally-loaded prompt, absence is a decision that needs a reason, and 'nobody has looked yet' is not one.

### Sibling-check protocol (mandatory)

For each candidate edit:
1. List the load-bearing claims in the prompt.
2. `grep` the rest of `system-prompts/` for prompts conveying any of those claims. Closest sibling first (e.g. `system-prompt-executing-actions-with-care.md` covers destructive-action confirmation; `system-prompt-doing-tasks-security.md` covers OWASP-style guards).
3. Drop a claim only after checking its deployed co-rendered owner, obsolescence, or tested model-default coverage. Preserve unique instructions for conditional features.
4. Whatever remains is what stays. Could be the full prompt minus a few sentences. Could be one sentence. Could be empty.

The user's framing: *"if the file contents aren't phrased similarly (same message conveyed) elsewhere, then trim it/cull it not wipe it"* — applies to *unique* content. *"something will get wiped if useless. and there will be many"* — applies to fully-duplicated/default/useless content. Both are true; the per-claim check is what decides which path each prompt takes.

**Step 2 is a claim about the corpus AFTER your edit lands, not before it — and when a whole
family is edited in one pass, that makes every cross-citation stale by construction.** Sibling X
covering a claim is only a reason to drop it if X still says it once your batch is on disk. On the
CC 2.1.237 managed-agents pass (10 files at once), the coverage claims were written against the
pre-trim corpus, so a claim dropped "because core-concepts has it" vanished entirely when
core-concepts dropped it too in the same batch. Two adversarial verification rounds could not
settle it: each refuted 9-10 of 10 files, mostly on the stale CITATION rather than on absent text,
and they disagreed with each other about which files were sound. Repairing prose never repairs the
bookkeeping, so the loop does not converge.

Settle it by computing instead: `node tools/checkFactCoverage.mjs --inventory <aot.json>
--set=<set> --ids=<changed ids>` in the patcher repo. It enumerates the names a
model must reproduce EXACTLY — endpoint paths, SDK method chains, CLI commands, object keys — and
asserts each still reaches the model somewhere in the set. On 2.1.237 it found 26 such facts across
7 of the 10 files reachable nowhere, and correctly did NOT flag four that the agent rounds claimed
were missing. Restore its list verbatim, re-run to zero, then stop. Use the adversarial pass for
PROSE a name-based gate cannot see, not to decide when you are done.

Losing an exact name is worse than carrying a duplicated sentence: a duplicated sentence costs
tokens, a missing `mcp_servers` limit or `client.beta.memory_stores.memories.update` makes the
model emit a call that fails at runtime.

### Candidates for removal (check their function first)

- **Generic caution and refusal hedges.** Remove rhetoric that adds no functional control. Preserve explicit authorization, input provenance and truthful coverage. The card reports strong results under particular safeguards; neither those results nor a system-prompt attribution of some over-refusals establish universal immunity or justify deleting unrelated controls.
- **Anti-laziness scaffolding.** "Be thorough." "Double-check your work." "Don't be lazy." Current models do the work; this is noise. The exception is early stopping: Opus 5.5, Fable 5.1 and Fable 5.2 do end turns while work is still owed (Fable 5.2 more often than 5.1: card pp. 34–35), so a specific statement of which stops are unwanted (Anthropic's own paragraph, calm prose) is a keep, not scaffolding.
- **CAPS theater.** `MUST`, `NEVER`, `ALWAYS`, `CRITICAL`, `STRICTLY`. Current models overtrigger on these. Plain directives outperform.
- **Negative framing.** "Don't X" → "Do Y" wherever a positive form exists. Per Anthropic's guide.
- **Always-on CTAs.** "End every reply with /schedule." "Always offer to commit." Current models follow literal CTAs and they become spam.
- **Restated rules.** A bullet that paraphrases the previous bullet adds zero information. Cut.
- **Motivational filler.** "Speed is the goal." "Persistence is the point." "Be careful with this." Sentence-of-rhetoric after a rule that already covers the rhetoric. Cut.
- **Validation-forward phrasing.** "It's okay to…", "Feel free to…", "If you'd like, …". Cut and state the rule directly.
- **Three examples of the same principle.** One example or zero is usually enough. Examples that show the same shape with different surface text are pure padding.
- **Stale references.** Mentions of features Anthropic removed, model IDs that no longer exist, internal-only knobs the model can't access.
- **Politeness scaffolding around constraints.** "Please default to…", "If possible, …". Cut to the bare directive.

### What's load-bearing (keep)

- Concrete constraints the model can't infer from context (e.g. "absolute paths only — agent threads reset cwd between bash calls").
- Output-shape requirements (JSON keys, character limits, frontmatter format).
- Variable contracts (`${VAR}` references — must match `identifierMap` in `system-prompts-lcc/baselines.json`).
- One representative example per non-obvious rule.
- Negative-framed rules where no positive form exists ("don't reference files you haven't opened" has no positive equivalent — keep).

### Test for every cut

After cutting, ask: did I lose information the model couldn't otherwise infer? If yes, restore. If no, the cut stands. Don't reason about whether the user "might want" the sentence — they want what passes this test.

## Mandatory: re-read Anthropic's prompting best practices before editing prompts

**The single canonical source for prompting principles in this repo:**
[`platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices`](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)

Fetch it fresh with `kindly-fetch` at the start of every session that touches prompt overrides, and read the model-specific Opus 5.5 and Fable 5.2 pages it links. Do not rely on training-data recall — Anthropic edits this page often, and prompt edits anchored on stale guidance produce regressions.

The digest below is a checklist, not a substitute. Read the URL.

**Editing checklist for Opus 5.5 + Fable 5.2** (the full cited list is §6 of `~/dev/anthropic-reference/Opus-5.5-Card-Digest.md`; read it):

1. **Say it once, at normal volume.** No CAPS or stacked NEVER/MUST; state the one real constraint with its reason.
2. **Remove generic caution without deleting contracts.** The Shade coding result was 0/2,872 direct-model compromises under its tested setup; GUI attacks included direct-model successes. Keep pasted-content provenance, concrete authorization and failure reporting. A benchmark score alone does not prove a prompt cut improves the harness.
3. **Keep authorization as a lookup.** Permission is only what the user wrote; relay it verbatim to subagents, tools and gates, and treat an approval you cannot point to as absent (card p.102). Keep the concrete gates (publish, push, destructive, credentials) as plain rules.
4. **Use one coherent authorization contract.** Existing scoped user authorization remains valid. Ask for material scope or consequence changes, and keep the protected-block exception: persistence does not authorize bypassing a deliberately denied operation.
5. **Separate thinking, progress transport and reply style.** Preserve adaptive thinking and useful updates; do not request hidden reasoning in replies. Opus 5.5 interim updates can be omitted by the client transport, so inspect the request and renderer before adding narration prose. Keep requested final reports complete.
6. **Report depth and provenance, not effort.** Say what was checked, sampled or inferred; name a dropped doubt or a departure from the plan. Cut "double-check" and "don't be lazy" nags.
7. **Scope both ways.** The request is the deliverable: finish all of it, and extras become follow-ups.
8. **Delegation text is about the brief and relay accuracy, not volume.** Plans handed to another model are self-contained.
9. **Leave harness mechanics alone**: the `<pasted_content>` marker, system-reminder tags, output-format sentinels, scan needles.
10. **Tool descriptions are contracts.** Keep parameters, limits and failure modes; move steering and worked examples out.
11. **Fable 5.2 applies approval and "never" rules as written.** Name the exact actions a rule covers and write its exception into the rule; unscoped cautions make it hold back routine work (Fable 5.2 prompting page, "Keep caution from piling up").
12. **Never ask for reasoning in the reply.** On Fable 5.2 a prompt that asks the model to write its reasoning into the response can trip the `reasoning_extraction` safeguard and return a refusal; rely on thinking instead.

For migrating prompts when Anthropic releases a new model (Opus 4.6 → 4.7, etc.), the [migration guide](https://docs.claude.com/en/docs/about-claude/models/migration-guide) is canonical. It documents breaking changes (`budget_tokens` → adaptive thinking, prefilled responses removed, sampling params removed on 4.7), silent default changes, and prompt-behavior shifts.

## Workflow when realigning drifted overrides after a CC version bump

This is the recurring task; do not skip reading the old→new baseline diff.

The Bun AOT bump pipeline (`~/dev/tweakcc-fixed/.claude/skills/showtime-skrabe/SKILL.md`) automates extraction and diffing (`D extract X.Y.Z` → `D diff X.Y.Z`), writing `$SHOWTIME_TMP/diff-X.Y.Z/drift.json` (`drifted`, `gone`, `inlineDrift`, `platformTagUpdates`), `new-bloat.json`, and `overlay-drift.json`.

For each `drifted` override in `drift.json`:

1. **Read the old→new baseline diff** (`oldBaseline` vs new candidate(s)) alongside the current override at `system-prompts-lcc/<id>.md`. Never just bump `ccVersion:` without reading what Anthropic added, deleted, or restructured.
2. **Apply the editing checklist above** (Opus 5.5 + Fable 5.2 digests + fresh Anthropic prompting guide). Keep unique functional rules, drop new bloat, and remove obsolete counters if Anthropic deleted the scaffolding they addressed.
3. **Preserve exact `${VAR}` slots** from the new baseline's `identifierMap` (substitute the inlined literal if Anthropic constant-folded a variable).
4. **Emit per-ID patch JSON into `$SHOWTIME_TMP/wave-out-X.Y.Z/`** and merge atomically via `D merge-wave X.Y.Z` (never edit `baselines.json` or `reviewed-skips.json` concurrently across workers).
5. **Run all 5 AOT gates**: `D verify X.Y.Z` (3-arch `applySafetyHarness.mjs --overlay-dir`, tag/frontmatter/stale-reinjection integrity, sandboxed `tuiSmoke` + `turnProbe` wire assertions, repo CI if `src/` changed, and `rewindSmoke.mjs`).
6. **Commit & push** with a one-line rationale explaining what changed and why. **This repo is public**, so a commit message must not quote prompt content, name Anthropic-internal identifiers or offsets, enumerate per-id cuts, or narrate the pipeline.

Just bumping `ccVersion:` without reading the diff is the lazy path. Don't take it.

For comparison points on what minimal coding-agent prompts look like:
- [pi (pi.dev / earendil-works/pi)](https://github.com/earendil-works/pi) — minimal terminal coding harness. Built-in tools are only `read`, `write`, `edit`, `bash`, `grep`, `find`, `ls`. **Skipped on purpose**: no sub-agents, no plan mode, no permission popups, no built-in to-dos ("they confuse models"), no background bash, no MCP. Every "this prompt teaches the model how to use feature X" override is a candidate for nuke if we don't use feature X. Anti-bloat target.
- Factory Droid — leaked prompt at [gist 8c5b16f4...](https://gist.github.com/AshikNesin/8c5b16f4f50734d1413bce4002223e22) shows heavy phase gates and CAPS theater; use as **anti-pattern**, not inspiration. The "~800 tokens" figure for older Droid versions (extracted via [tweakdroid](https://github.com/skrabe/tweakdroid)) does not describe the current leaked prompt.

## Workflow: cull pass with user in the loop (do NOT cull autonomously at scale)

When the user asks for a cull pass — phrasings like "do a cull pass", "lobotomize", "cull useless prompts", "lobotomized v2" — do NOT autonomously decide what to nuke. Run this protocol instead:

1. **Group all overrides** by topic / subtopic (system-prompts → tone, tasks, memory, plan-mode, etc.; tool-descriptions → bash, edit, write, etc.; agent-prompts → coding agents, security, etc.; system-reminders; data; skills).
2. **Number every prompt** within its group.
3. For each prompt, write a **one-line TLDR** of what it asserts and how often it's injected (always-on / per-tool / per-feature / per-skill).
4. Present the list. **Wait** for the user to pick which prompts to nuke / trim / leave.
5. Apply ONLY the cuts the user named. For trims, follow the trim-don't-wipe rule above (sibling-check, then drop duplicates).
6. Re-apply, smoke-test, report. Do not push without confirmation.

Per-version-bump realignment (rename / inline / archive when CC restructures) is a separate workflow — that's surgical per-prompt work and you handle it directly. The above is for *cleaning-up-bloat* passes.

## Repo layout

```
~/.tweakcc/lobotomized-claude-code/              ← THIS repo (public, remote skrabe/lobotomized-claude-code)
  system-prompts-lcc/                            ← lean override-only set (~1,026 files)
    *.md                                         ← modified overrides + 23 inline-*.md (untouched stock prompts have no file)
    baselines.json                               ← self-contained tweakcc-aot-baselines-v1 manifest + platform-scoped unmodifiedClaims
  reviewed-skips.json                            ← context-scoped non-bloat skip ledger (binary-only skips reopen if wire-visible)
  system-reminders/                              ← shared reminder overrides
~/.tweakcc/system-prompts                        ← symlink → ./lobotomized-claude-code/system-prompts-lcc
~/.tweakcc/skrabe-overlay/                       ← private Layer-1 overlay (~15 KB woven host(s) + .base-hashes.json), layered via overlayDirs
~/.tweakcc/config.json                           ← user's tweakcc settings (settings.overlayDirs, toggles, themes)
~/.tweakcc/native-binary.backup                  ← pristine CC binary (SHA-256 verified before apply; delete only after confirmed claude update)
~/.tweakcc/orphans-removed-for-X.Y.Z/            ← overrides archived when CC removed their prompt
~/dev/tweakcc-fixed/                             ← the patcher (skrabe/tweakcc-fixed, direct fork of Piebald-AI/tweakcc)
```

Each `.md` in `system-prompts-lcc/` has frontmatter:

```markdown
<!--
name: 'Tool Description: Edit'
description: ...
ccVersion: 2.1.340
variables:
  - MUST_READ_FIRST_FN
  - ADDITIONAL_EDIT_GUIDELINES_NOTE
-->
<the override content; ${VAR} interpolations matching baselines.json identifierMap>
```

The `variables:` list is metadata; the actual binding contract is the prompt's entry in `system-prompts-lcc/baselines.json` (`pieces`, `identifiers`, `identifierMap`).

## How it works (Bun AOT, CC ≥ 2.1.340)

1. Claude Code ships as a compiled **Bun AOT (`BUNAOT01`)** native binary (Mach-O on macOS arm64, ELF on Linux arm64/x64 — no `cli.js`). Prompts live in the binary's `StringConstants` pool (UTF-8 / UTF-16LE) and `.zst`-compressed text assets.
2. `tweakcc-fixed --apply` (`src/aot/`) reads `system-prompts-lcc/*.md` + `baselines.json` plus any layered `settings.overlayDirs` / `--overlay-dir` (such as `~/.tweakcc/skrabe-overlay/`), matches each override's baseline safely (skipping atom-shared or `unmodifiedClaims` multi-consumer strings), applies enabled native machine-code patches (`src/aot/codePatches.ts`) and the embedded preload runtime (`src/aot/preloadRuntime.ts`), repacks the binary (`src/aot/binaryPack.ts`), and re-signs ad-hoc on macOS.
3. **Zero stub sync & Day-0 compatibility:** because `baselines.json` is colocated in `system-prompts-lcc/`, `tweakcc-fixed` never recreates 21,000 pristine stubs. If CC updates ahead of `baselines.json`, `--apply` runs in Day-0 mode (applying compatible overrides cleanly), while `--validate-system-prompts` strictly exits 1 unless `--allow-day0` is passed.

## Tweakcc-fixed (the patcher this repo depends on)

`skrabe/tweakcc-fixed` is the user's **direct fork of `Piebald-AI/tweakcc`** (`origin` = `skrabe/tweakcc-fixed`, `upstream` = `Piebald-AI/tweakcc`, fetch-only — never `git merge upstream/main`). See [`tweakcc-fixed/AGENTS.md`](https://github.com/skrabe/tweakcc-fixed/blob/main/AGENTS.md) for patcher internals.

## When CC releases a new version (the recurring task)

Run the 5-step Bun AOT bump in `~/dev/tweakcc-fixed/.claude/skills/showtime-skrabe/SKILL.md`:

1. `claude update` + `D extract X.Y.Z` (parallel 3-arch AOT inventory extraction + stock wire capture).
2. `D diff X.Y.Z` (computes `drift.json`, `new-bloat.json`, and `overlay-drift.json` deterministically in ~1–2s).
3. Single-wave parallel realign (Track A) + new-bloat triage (Track B) + `/skrabe` overlay re-weave if `overlay-drift.json` is non-empty, merged atomically with `D merge-wave X.Y.Z`.
4. `D verify X.Y.Z` (5 real AOT gates: 3-arch `applySafetyHarness.mjs --overlay-dir`, content integrity, sandboxed `tuiSmoke` + `turnProbe`, repo CI if `src/` changed, `rewindSmoke.mjs`).
5. Commit & push this repo, then `D ship X.Y.Z` (parallel Mac + `hermes`/`omarchy` single-pass bake — **zero npm release needed** on data-only bumps!).

## Verification rule: every `${VAR}` must exist in `baselines.json`

**The bug class to prevent.** When Anthropic refactors a prompt, they may constant-fold or rename a previously-interpolated variable. If an override still carries an unescaped `${OLD_VAR}` absent from its baseline's `identifierMap`, the override is skipped or renders literal `${OLD_VAR}`.

**The rule.** For each non-`inline-*` `.md` in `system-prompts-lcc/`, every unescaped `${IDENTIFIER}` reference in the body MUST appear as a value in that prompt's `identifierMap` in `system-prompts-lcc/baselines.json`.

```python
# scan_orphan_variables.py
import json, os, re
USER_DIR = os.path.expanduser('~/.tweakcc/lobotomized-claude-code/system-prompts-lcc')
by_id = {p['id']: p for p in json.load(open(os.path.join(USER_DIR, 'baselines.json')))['prompts']}

problems = []
for fname in sorted(os.listdir(USER_DIR)):
    if not fname.endswith('.md') or fname.startswith('inline-'): continue
    pid = fname[:-3]
    if pid not in by_id: continue
    body = re.sub(r'^<!--.*?-->\s*\n?', '', open(os.path.join(USER_DIR, fname)).read(), flags=re.DOTALL)
    refs = {m.group(2) for m in re.finditer(r'(\\?)\$\{([A-Z_][A-Z0-9_]*)', body) if m.group(1) != '\\'}
    valid = set(by_id[pid].get('identifierMap', {}).values())
    orphan = refs - valid
    if orphan:
        problems.append((pid, sorted(orphan), sorted(valid)))

for pid, orphan, valid in problems:
    print(f"{pid}.md\n  ORPHAN: {orphan}\n  valid:  {valid}\n")
print(f"\nTotal: {len(problems)} files with broken references")
```

**Resolutions per orphan:**
- Renamed → swap to the new name from `identifierMap`.
- Constant-folded into literal text → substitute the literal text from the new baseline's `pieces`.
- Intentionally literal placeholder → escape as `\${VAR}`.

Keep `variables:` frontmatter in sync with used slots, treating `baselines.json`'s `identifierMap` as the binding contract.

## Recurring failure modes (Bun AOT)

- **`baselines.json targets CC X, but target binary is CC Y`** — `--validate-system-prompts` failed strictly on a newer CC (use `--allow-day0` to validate Day-0 compatibility, or run `showtime-skrabe` to bump `baselines.json`).
- **`baseline missing for override`** — an `.md` exists in `system-prompts-lcc/` or `~/.tweakcc/skrabe-overlay/` without a matching entry in `baselines.json`.
- **Raw binary grep still shows cut text or misses `→`/`—` overrides** — replaced strings remain unreferenced in the pool and non-ASCII stores as UTF-16LE. Inspect via `node ~/dev/tweakcc-fixed/tools/lib/aotInventory.mjs <bin> /tmp/inv.json` or live wire capture (`tools/turnProbe.mjs`).
- **Pre-boundary prompt emptied → every interactive turn 400s** — never leave a prompt before `__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__` empty; rewrite instead.
- **`dist/index.mjs` is stale** — after editing `~/dev/tweakcc-fixed/src/`, run `pnpm build` before `--apply` or `applySafetyHarness.mjs`.

## Inspecting an AOT CC binary

```bash
node ~/dev/tweakcc-fixed/tools/lib/aotInventory.mjs ~/.tweakcc/native-binary.backup /tmp/aot-inv.json
```

Use `/tmp/aot-inv.json` (active `stringConstants` and decompressed text `assets`) or `node ~/dev/tweakcc-fixed/tools/turnProbe.mjs` (live `/v1/messages` wire capture) to verify what reaches the model.

## Day-to-day commands

```bash
# Apply all overrides to the installed CC binary (published npm package).
npx -y tweakcc-fixed@latest --apply

# Restore CC to its pristine state (preserves config.json).
npx -y tweakcc-fixed@latest --restore

# Open the tweakcc UI to toggle the non-prompt patches (themes, max-effort, etc.).
npx -y tweakcc-fixed@latest

# Testing UNPUBLISHED tweakcc-fixed changes: use the local build instead.
cd ~/dev/tweakcc-fixed && pnpm build && node dist/index.mjs --apply

# Sync overrides to GitHub.
cd ~/.tweakcc/lobotomized-claude-code && git add -A && git commit -m "..." && git push origin main
```

## The npm package IS the workflow (since 2.0.0)

`npx -y tweakcc-fixed@latest --apply` is the standard apply path — the package is published from [skrabe/tweakcc-fixed](https://github.com/skrabe/tweakcc-fixed) (2.0.0+; versions ≤ 1.0.5 were BenIsLegit's earlier fork, superseded). Use the local build (`node ~/dev/tweakcc-fixed/dist/index.mjs`) only for tweakcc-fixed changes that aren't published yet — the published build always lags the working tree mid-development.

## Things to surface (not assume)

- If you're about to delete or replace a prompt the user spent time editing, check `git log -- system-prompts/<file>.md` first and surface what you'd lose.
- If you're about to commit changes the user didn't ask for, ask. The user is opinionated about what goes into their fork.
- If a CC release breaks more patches than you can fix in one pass, list what fails and what would be needed; let the user decide priority.
- If the user mentions a different prompt-engineering pattern (e.g. a new skill they like, a fix from someone's blog post), incorporate it — they're tracking the ecosystem actively.

## Personality of the work

The user values:
- Direct, specific writing — no "best practices" hand-waving, no AI-voice softeners
- Real numbers over claims — measure tokens before claiming a cut
- Surgical edits — don't refactor adjacent stuff that wasn't asked
- Tables and bullets when they earn their keep, not as default
