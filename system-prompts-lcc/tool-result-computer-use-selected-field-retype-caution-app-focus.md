<!--
name: 'Tool Result: Computer Use Selected Field Retype Caution (App Focus)'
description: >-
  Computer Use tool result variant advising the model on retyping selected field
  text, checking app_screenshot afterwards, and handling app_focus refusal.
ccVersion: 2.1.340
-->
); retype old text only where the picture shows it end short of the field's edge, since a field can hold more than it shows; otherwise do not overwrite, and report that instead. Check an app_screenshot afterwards. If app_focus is refused, leave it at that; if you stop here, or a later call fails, 
