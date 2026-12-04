<!--
name: 'Data: organization sign-in ended — startup refused'
description: >-
  Startup refusal when the user's organization sign-in has been removed, with
  how to sign in again.
ccVersion: 2.1.336
variables:
  - DATA_ORGANIZATION_SIGN_IN_ENDED_STARTUP_REFUSED_VAR_0
  - DATA_ORGANIZATION_SIGN_IN_ENDED_STARTUP_REFUSED_VAR_1
  - DATA_ORGANIZATION_SIGN_IN_ENDED_STARTUP_REFUSED_VAR_2
-->
Claude Code did not start because your sign-in to your organization has ended. ${DATA_ORGANIZATION_SIGN_IN_ENDED_STARTUP_REFUSED_VAR_0()?`To sign in again, run ${DATA_ORGANIZATION_SIGN_IN_ENDED_STARTUP_REFUSED_VAR_1()}.`:DATA_ORGANIZATION_SIGN_IN_ENDED_STARTUP_REFUSED_VAR_2()}
