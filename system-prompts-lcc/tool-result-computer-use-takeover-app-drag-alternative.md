<!--
name: 'Tool result: takeover alternative app_drag'
description: >-
  er-map entry naming app_drag as background alternative when screen takeover is
  needed.
ccVersion: 2.1.340
-->
app_drag presses at one point and releases at another inside one window of a granted application without taking over the screen. Not every app takes that for a drag, and the result does not tell: look with app_screenshot afterwards. Its coordinates are those of an app_screenshot of that window, not of the screen.
