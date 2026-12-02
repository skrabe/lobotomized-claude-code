<!--
name: 'Tool Result: Read image file too large'
description: >-
  Read tool error when an image file exceeds the image read limit, with resize
  advice or the format-specific hint.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_READ_IMAGE_FILE_TOO_LARGE_VAR_0
  - TOOL_RESULT_READ_IMAGE_FILE_TOO_LARGE_VAR_1
  - TOOL_RESULT_READ_IMAGE_FILE_TOO_LARGE_VAR_2
  - TOOL_RESULT_READ_IMAGE_FILE_TOO_LARGE_VAR_3
-->
File is too large to read as an image (the limit is ${TOOL_RESULT_READ_IMAGE_FILE_TOO_LARGE_VAR_0(TOOL_RESULT_READ_IMAGE_FILE_TOO_LARGE_VAR_1)}): ${TOOL_RESULT_READ_IMAGE_FILE_TOO_LARGE_VAR_2}. ${TOOL_RESULT_READ_IMAGE_FILE_TOO_LARGE_VAR_3()??"If it is an image, resize it or export a smaller copy, then read that."}
