<!--
name: 'Tool result: app listed element elsewhere'
description: Refusal body when the element_index no longer names what is at its position.
ccVersion: 2.1.340
variables:
  - TOOL_RESULT_APP_LISTED_ELEMENT_ELSEWHERE_VAR_0
  - TOOL_RESULT_APP_LISTED_ELEMENT_ELSEWHERE_VAR_1
-->
${TOOL_RESULT_APP_LISTED_ELEMENT_ELSEWHERE_VAR_0} no longer names what is at its position. Either that element is gone, or what is there now${TOOL_RESULT_APP_LISTED_ELEMENT_ELSEWHERE_VAR_1} belongs to a different page inside this window (an embedded page, or the page around one), so your element is probably covered. Take a fresh app_screenshot and aim at what you can see there, by its own element_index or by coordinate.
