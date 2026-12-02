<!--
name: 'Plugin validate: engine state.set matcher not literal'
description: >-
  Hooks-module scan refusal when a module reading engine values has a state.set
  matcher whose plugin and key are not literals
ccVersion: 2.1.334
-->
this module reads the engine's values, and this state.set matcher may name one the scan cannot list; write its plugin and key (a gate's id too) as literals, { plugin: "engine", key: "mode" }, there or in a const used for nothing else
