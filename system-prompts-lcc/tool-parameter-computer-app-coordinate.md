<!--
name: 'Tool Parameter: Computer App Coordinate'
description: >-
  Defines app_* (x, y) coordinates in the last app_screenshot's full-resolution
  frame.
ccVersion: 2.1.340
-->
(x, y) in pixels of the most recent app_screenshot's full-resolution coordinate frame (reported with every scaled app_screenshot; equal to the image's pixels for unscaled ones — the AX summary lines use the same space). (0, 0) is the frame's top-left corner; an app_screenshot of the window is required first. Mutually exclusive with element_index and target.
