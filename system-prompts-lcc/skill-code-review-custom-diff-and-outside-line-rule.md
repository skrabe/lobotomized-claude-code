<!--
name: 'Skill: /code-review custom diff command and outside line rule'
description: >-
  Code-review instruction telling the model to use any alternate diff command
  given and preserve verbatim lines outside the findings list.
ccVersion: 2.1.340
-->


Where the instructions gave another command for the diff, use that one in place of `git diff`. If they had you put a line for the user outside the list, such as one on the effort level or on REVIEW.md, put it in the same place again, word for word. 
