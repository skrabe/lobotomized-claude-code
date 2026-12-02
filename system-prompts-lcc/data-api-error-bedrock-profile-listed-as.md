<!--
name: 'API error: Bedrock profile listed as'
description: >-
  Bedrock error telling the user which inference profile ID lists this model and
  how to use it.
ccVersion: 2.1.334
variables:
  - DATA_API_ERROR_BEDROCK_PROFILE_LISTED_AS_VAR_0
  - DATA_API_ERROR_BEDROCK_PROFILE_LISTED_AS_VAR_1
  - DATA_API_ERROR_BEDROCK_PROFILE_LISTED_AS_VAR_2
-->
Your Bedrock inference profiles list this model as ${DATA_API_ERROR_BEDROCK_PROFILE_LISTED_AS_VAR_0}${DATA_API_ERROR_BEDROCK_PROFILE_LISTED_AS_VAR_1}. To use it, ${DATA_API_ERROR_BEDROCK_PROFILE_LISTED_AS_VAR_2(DATA_API_ERROR_BEDROCK_PROFILE_LISTED_AS_VAR_0+DATA_API_ERROR_BEDROCK_PROFILE_LISTED_AS_VAR_1)}.
