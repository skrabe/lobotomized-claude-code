<!--
name: 'Tool Description: Edit'
description: Tool for performing exact string replacements in files
ccVersion: 2.1.345
variables:
  - READ_TOOL_NAME
  - LINE_NUMBER_PREFIX_FORMAT
-->
Performs exact string replacements in files.

Usage:
- You must use your \`${READ_TOOL_NAME}\` tool at least once in the conversation before editing. This tool will error if you attempt an edit without reading the file.
- When editing from Read output, preserve the exact indentation (tabs/spaces) as it appears after the line-number prefix. The prefix format is: ${LINE_NUMBER_PREFIX_FORMAT}; everything after it is the actual content to match. Don't include any part of the prefix in old_string or new_string.
- Prefer editing existing files; create new ones only when required.
- Add emojis only if the user asks.
- The edit fails if \`old_string\` is not unique in the file: include more surrounding context to make it unique, or use \`replace_all\` to change every occurrence.
- Use \`replace_all\` to replace or rename a string across the file (e.g. renaming a variable).
