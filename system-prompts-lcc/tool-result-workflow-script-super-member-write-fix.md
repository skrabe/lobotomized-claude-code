<!--
name: 'Tool result: workflow script super write fix'
description: >-
  Fix hint appended to the workflow-script super-member-write error explaining
  how to write it instead.
ccVersion: 2.1.334
-->
Write this.x = value where x has no setter, or Reflect.set(Parent.prototype, 'x', value, this). In a static method, use Parent in place of Parent.prototype.
