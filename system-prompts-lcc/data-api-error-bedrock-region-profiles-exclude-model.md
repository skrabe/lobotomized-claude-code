<!--
name: 'API error: Bedrock region profiles exclude model'
description: Bedrock error when the region's inference profiles don't include this model.
ccVersion: 2.1.334
variables:
  - DATA_API_ERROR_BEDROCK_REGION_PROFILES_EXCLUDE_MODEL_VAR_0
  - DATA_API_ERROR_BEDROCK_REGION_PROFILES_EXCLUDE_MODEL_VAR_1
-->
Your Bedrock inference profiles for this region don't include this model.${DATA_API_ERROR_BEDROCK_REGION_PROFILES_EXCLUDE_MODEL_VAR_0?DATA_API_ERROR_BEDROCK_REGION_PROFILES_EXCLUDE_MODEL_VAR_1:" Choose a different model."}
