<!--
name: 'Data: settings validation error (number below minimum)'
description: >-
  Validation error for a number below its minimum ("greater than or equal to"
  when inclusive, else "greater than"); part of the settings validation failure
  the model reads after a failed settings edit.
ccVersion: 2.1.334
variables:
  - DATA_SETTINGS_VALIDATION_NUMBER_MINIMUM_VAR_0
-->
Number must be ${DATA_SETTINGS_VALIDATION_NUMBER_MINIMUM_VAR_0.inclusive?"greater than or equal to":"greater than"} ${DATA_SETTINGS_VALIDATION_NUMBER_MINIMUM_VAR_0.minimum}
