<!--
name: 'Data: API error GovCloud FIPS host hint'
description: >-
  Connection error hint naming the AWS GovCloud host requests go to and asking
  the admin to allow it
ccVersion: 2.1.336
variables:
  - DATA_API_ERROR_GOVCLOUD_FIPS_HOST_HINT_VAR_0
  - DATA_API_ERROR_GOVCLOUD_FIPS_HOST_HINT_VAR_1
-->
 · In AWS GovCloud, Claude Code sends your requests to ${new DATA_API_ERROR_GOVCLOUD_FIPS_HOST_HINT_VAR_0(DATA_API_ERROR_GOVCLOUD_FIPS_HOST_HINT_VAR_1).host}. If your network blocks that host, ask your admin to allow it or to set another address in the admin console.
