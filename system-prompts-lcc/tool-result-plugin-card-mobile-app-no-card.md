<!--
name: 'Tool result: plugin card mobile app no card'
description: >-
  Notes that the user's latest message came from the iOS or Android app, which
  may not show the plugin card, so the no-text-description rule may not apply
ccVersion: 2.1.336
variables:
  - TOOL_RESULT_PLUGIN_CARD_MOBILE_APP_NO_CARD_VAR_0
-->
When this call was made, the user's latest message had come from the Claude iOS or Android app. Some versions of those apps do not show this card, so the user may have seen no card there. The Claude web and desktop apps can show it in this conversation. The tool description's line about not describing plugins in text assumes a card that the user can see. ${TOOL_RESULT_PLUGIN_CARD_MOBILE_APP_NO_CARD_VAR_0}
