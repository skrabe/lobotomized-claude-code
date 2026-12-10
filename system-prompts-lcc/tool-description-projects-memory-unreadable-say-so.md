<!--
name: 'Tool Description: projects memory unreadable, say so'
description: >-
  Tells Claude that without memory tools it cannot read the project's memory and
  should say so rather than claim nothing was saved
ccVersion: 2.1.340
-->
If this session offers memory tools, use them to read the project's memory. If it offers none, this session cannot read the project's memory: when you find no record of something the user expects from before, say that the project's memory cannot be read here, not that nothing was saved.
