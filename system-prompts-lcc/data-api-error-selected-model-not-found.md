<!--
name: 'Data: API error selected model not found'
description: >-
  API error for a 404 on the selected model, saying it may not exist or be
  inaccessible and naming the command to pick another model
ccVersion: 2.1.336
variables:
  - DATA_API_ERROR_SELECTED_MODEL_NOT_FOUND_VAR_0
  - DATA_API_ERROR_SELECTED_MODEL_NOT_FOUND_VAR_1
  - DATA_API_ERROR_SELECTED_MODEL_NOT_FOUND_VAR_2
-->
There's an issue with the selected model (${DATA_API_ERROR_SELECTED_MODEL_NOT_FOUND_VAR_0(DATA_API_ERROR_SELECTED_MODEL_NOT_FOUND_VAR_1)}). It may not exist or you may not have access to it.${DATA_API_ERROR_SELECTED_MODEL_NOT_FOUND_VAR_2?` Run ${DATA_API_ERROR_SELECTED_MODEL_NOT_FOUND_VAR_2} to pick a different model.`:""}
