<!--
name: 'Tool description: Bash find/grep skip Library containers'
description: >-
  Bash prompt note that find and grep skip ~/Library/Containers and Group
  Containers unless named, and this is no safeguard.
ccVersion: 2.1.334
-->
`find` and `grep` each skip `~/Library/Containers` and `~/Library/Group Containers` (other apps' data) unless its own arguments name one, so a plain search from above says nothing about them. This is no safeguard: `find -exec`, `-delete`, `-print0`, `grep -Z`, `--null` and others still go in.
