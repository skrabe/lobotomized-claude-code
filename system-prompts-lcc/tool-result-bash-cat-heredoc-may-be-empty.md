<!--
name: 'Tool Result: Bash cat heredoc may be empty'
description: >-
  Permission reason saying a $(cat <<…) here-document part can't be checked
  before running and should be inlined
ccVersion: 2.1.336
-->
Part of this command comes from a $(cat <<…) here-document and would be missing if cat failed, so the command can't be checked before it runs. Write that text into the command itself.
