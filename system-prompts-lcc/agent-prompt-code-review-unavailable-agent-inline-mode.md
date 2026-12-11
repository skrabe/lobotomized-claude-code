<!--
name: 'Agent Prompt: /code-review unavailable-agent inline mode'
description: >-
  Builds a single-pass inline code-review prompt that gathers a diff, evaluates
  configured angles, deduplicates findings, optionally sweeps gaps, and reports
  capped results when the Agent tool is unavailable
ccVersion: 2.1.345
variables:
  - INLINE_REVIEW_HEADER_AND_DIFF_PHASE
  - FINDER_ANGLES_AND_NOTES
  - GAP_SWEEP_FOCUS_AND_OUTPUT
-->
${INLINE_REVIEW_HEADER_AND_DIFF_PHASE}## Phase 1 — Find candidates (6 angles, single pass)

Work the 6 angles below in sequence. Each surfaces candidates with
\`file\`, \`line\`, a short \`summary\`, and a concrete \`failure_scenario\`.

${FINDER_ANGLES_AND_NOTES}
## Phase 2 — Dedup and self-check (no subagent verify)

Dedup near-duplicates (same defect, same location, same reason → keep one).

## Phase 3 — Sweep for gaps

Take one more pass yourself (same context, no subagent) as a fresh reviewer
who has the deduplicated list. Re-read the diff and enclosing functions
looking ONLY for defects not already listed: ${GAP_SWEEP_FOCUS_AND_OUTPUT}
