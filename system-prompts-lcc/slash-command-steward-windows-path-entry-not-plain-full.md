<!--
name: 'Slash Command: /steward Windows PATH Entry Not Plain Full Path'
description: >-
  /steward PATH-check reason stating an entry is empty, relative,
  tilde-prefixed, or uses special segments Git Bash may resolve from cwd.
ccVersion: 2.1.340
-->
isn't a plain full path (it is empty, as at a doubled or trailing colon, or relative, or begins with "~", or holds a backslash, ".", "..", /proc or /dev), which Git Bash may read from the current folder
