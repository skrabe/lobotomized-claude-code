<!--
name: 'Tool Description: Invoke skill'
description: >-
  Tool description for invoking available skills, including skill name
  selection, optional arguments, scoped skill names, and avoiding duplicate
  invocation when a skill is already loaded
ccVersion: 2.1.355
variables:
  - SKILL_LISTING_SOURCE_PHRASE
  - SKILL_TAG_NAME
-->

Load a skill's instructions, or run it in a subagent. Do it before starting a task that a listed skill covers, or when the user names one (`/<name>`). Skills appear in a system-reminder listing${SKILL_LISTING_SOURCE_PHRASE}. A background skill returns an agent name and delivers its result later.

- `skill`: exact name as listed, without the slash. Plugin skills are `plugin:skill`; directory-scoped ones have a path prefix (`apps/web:deploy`). With several variants, use the one closest to the files you're working on.
- `args`: optional arguments.

Built-in commands such as `/help` and `/clear` are not skills. If a `<${SKILL_TAG_NAME}>` block is present this turn, the skill is already loaded.
