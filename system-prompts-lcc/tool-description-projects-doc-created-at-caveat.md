<!--
name: 'Tool Description: Projects doc created_at vs updated_at caveat'
description: >-
  Guidance for the model noting that edits before Dec 5, 2026 lack updated_at so
  created_at cannot distinguish recency and to ask the user on conflicts.
ccVersion: 2.1.340
-->
created_at is the day of the first save. Edits before December 5, 2026 left no updated_at, so created_at alone cannot show which of two older docs is current. If they disagree, ask the user which is right.
