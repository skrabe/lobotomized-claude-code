<!--
name: 'Data: modelPricing setting description (part 4 of 12)'
description: >-
  Description of the `modelPricing` setting in Claude Code's settings JSON
  schema. The model reads it through /update-config and settings validation
  errors; it is also shown to users in the settings help.
ccVersion: 2.1.334
-->
(the per-Mtok price labels in /model stay at list). "overrides" maps a model ID to its USD-per-million-token rates, each 0 to 10000. A row needs input, output, cacheRead, and cacheWrite5m and cacheWrite1h; the legacy cacheWrite is the price for whichever of those two is not set. Older versions skip a row without cacheWrite. longPrompt, with abovePromptTokens and all five rates, is for models with a different price for long prompts, such as Haiku 5.5. A matching row is charged exactly as written; fast-mode and US-data-residency surcharges are not added on top. 
