<!--
name: 'Skill: /ship usage on non-GitHub code hosts'
description: >-
  Usage description of /ship behavior on non-GitHub hosts (gitlab.com and
  others), covering review, commit/push warnings, and watch handoff.
ccVersion: 2.1.340
-->
On another code host, it reviews the branch and watches it. In a terminal, if the branch isn't on the remote yet, it first warns that the project may be public, commits any uncommitted work, and pushes. On gitlab.com, the push also asks for the merge request. On other hosts, it opens none. Where it leaves the push alone, Claude may offer it after the review, and then /
