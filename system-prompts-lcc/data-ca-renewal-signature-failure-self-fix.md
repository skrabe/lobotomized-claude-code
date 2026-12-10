<!--
name: 'Data: CA renewal signature failure self fix'
description: >-
  Arm telling the user to re-issue certificates with authority key identifiers
  or trust only the current CA in the system store and NODE_EXTRA_CA_CERTS
ccVersion: 2.1.340
-->
Have the certificates re-issued with authority key identifiers, or, if only one of the two CAs still signs your servers' certificates, trust only that one in the system certificate store and the NODE_EXTRA_CA_CERTS file.
