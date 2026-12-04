<!--
name: 'Data: organization sign-in ended — sign in again'
description: >-
  Recovery sentence for an ended organization sign-in: run the login command, or
  ask the administrator; optionally followed by the own-account/logout tail.
ccVersion: 2.1.336
variables:
  - DATA_ORGANIZATION_SIGN_IN_ENDED_SIGN_IN_AGAIN_VAR_0
  - DATA_ORGANIZATION_SIGN_IN_ENDED_SIGN_IN_AGAIN_VAR_1
  - DATA_ORGANIZATION_SIGN_IN_ENDED_SIGN_IN_AGAIN_VAR_2
-->
To sign in again, run ${DATA_ORGANIZATION_SIGN_IN_ENDED_SIGN_IN_AGAIN_VAR_0()}. If you cannot sign in again, ask your administrator for help.${DATA_ORGANIZATION_SIGN_IN_ENDED_SIGN_IN_AGAIN_VAR_1()==="hybrid"?"":DATA_ORGANIZATION_SIGN_IN_ENDED_SIGN_IN_AGAIN_VAR_2}
