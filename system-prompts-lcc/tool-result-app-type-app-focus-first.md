<!--
name: 'Tool result: app_type start with app_focus'
description: >-
  Every way on starts with app_focus on this field followed at once by the next
  call; explains focus risk.
ccVersion: 2.1.340
-->
this field holds text, and text in it is selected now, so typing would replace it; no text was written. The selection can be app_type's own doing, with nothing looking selected in the screenshot: it gives the field the keyboard focus, and a single-line field can select all its text on taking it. A repeat ends the same. Every way on starts with app_focus on THIS field, and the next call must follow at once: until it does, a key pressed in that app can replace all of the text; afterwards the keyboard focus in that app stays in this field. 
