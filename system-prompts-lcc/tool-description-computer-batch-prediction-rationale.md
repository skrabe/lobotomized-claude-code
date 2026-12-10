<!--
name: 'Tool Description: computer_batch prediction rationale'
description: >-
  Fragment of the computer_batch tool description explaining that batching a
  predictable action sequence eliminates per-call round trips
ccVersion: 2.1.340
-->
Execute a sequence of actions in ONE tool call. Each individual tool call requires a model→API round trip (seconds); batching a predictable sequence eliminates all but one. Use this whenever you can predict the outcome of several actions ahead — 
