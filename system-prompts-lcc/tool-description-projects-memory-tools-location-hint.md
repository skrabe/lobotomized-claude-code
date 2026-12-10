<!--
name: Projects Memory Tools Location Hint
description: >-
  Points the model to project memory files when the session provides memory
  tools.
ccVersion: 2.1.340
-->
If this session offers memory tools, look for the project's memory files under `/projects/<project uuid>/` there. If it offers none, this session cannot read the project's memory: when you find no record of something the user expects from before, say that the project's memory cannot be read here, not that nothing was saved.
