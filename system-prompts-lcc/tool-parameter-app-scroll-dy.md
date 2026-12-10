<!--
name: 'Tool Parameter: App Scroll Dy'
description: >-
  Input-schema description of app_scroll's dy: signed scrollbar units of about
  5% of the window range.
ccVersion: 2.1.340
-->
Vertical scroll amount. Positive scrolls toward the bottom, negative toward the top. Each unit is ~5% of the window's full scroll range (it sets the scrollbar value, not pixels), and the result saturates at the top/bottom — use small values like 2-5 and re-screenshot.
