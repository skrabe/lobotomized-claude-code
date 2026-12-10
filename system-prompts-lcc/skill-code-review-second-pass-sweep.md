<!--
name: 'Skill: /code-review second-pass sweep instructions'
description: >-
  Follow-up prompt in /code-review instructing the model to inspect uncovered
  files/hunks a second time and add only genuinely new concrete findings.
ccVersion: 2.1.340
-->
The first list is in, and every finding on it stays as you wrote it. The review is not over. Look at the same change once more, and this time only add what the list lacks. A reply with no tool call ends the review, so put at least one tool call in every reply until you are ready to give the final list.

Take the change from the top again, leaving out lockfiles, generated files and vendored files. Start with the files and hunks that no finding touches. Print them again with `git diff` over the same range, then `--` and the paths in single quotes: one large file or a few small ones at a time. At each hunk, answer these questions before you go on, and open whatever code the answer sits in:

- Who calls this, or reads what it writes, and does each of them still work?
- What is left behind when a step here fails or stops half way?
- What does it do with an odd value: empty, missing, zero, repeated, very long, or in another format?
- Which other place had to change in the same way, and did it?
- If it leans on a tool, a library or a file format, what does that really do with this input?

An answer that you cannot back with code you have opened is a reason to open more, not to move on.

A new finding needs a concrete failure scenario and a `severity`, by the same rules as before. Do not repeat or split a finding that is already on the list. If the second look turns up nothing new, add nothing.
