<!--
name: 'Tool result: git bundle packed-refs not plain file'
description: Refusal lead when packed-refs in the git directory is not a plain file.
ccVersion: 2.1.340
-->
Not uploading this working tree: packed-refs in its git directory (usually .git/packed-refs) is not one plain file: it is a link, has a second name (a hard link, as tools that merge identical files make), is a folder or a special file, is missing where git needs it, or could not be examined. Git normally writes a plain file with one name there. Check with ls -l: a link shows an arrow (->), and the number after the permissions counts the names. If it is a plain file and that number is above 1, copy the file, move the copy over it (cp, then mv; git reads the copy the same), and retry. If it is anything else, start from a fresh clone of the repository instead (your uncommitted changes stay in this folder); where git itself writes links there (its core.preferSymlinkRefs setting), switch that setting off first.
