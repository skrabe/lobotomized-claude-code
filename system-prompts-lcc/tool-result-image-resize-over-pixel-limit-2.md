<!--
name: 'Tool Result: Image Resize — image is over the pixel dimension limit'
description: >-
  States the image's pixel dimensions and that they exceed the allowed
  width-by-height limit.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_IMAGE_RESIZE_OVER_PIXEL_LIMIT_2_VAR_0
  - TOOL_RESULT_IMAGE_RESIZE_OVER_PIXEL_LIMIT_2_VAR_1
  - TOOL_RESULT_IMAGE_RESIZE_OVER_PIXEL_LIMIT_2_VAR_2
  - TOOL_RESULT_IMAGE_RESIZE_OVER_PIXEL_LIMIT_2_VAR_3
-->
Unable to send image — at ${TOOL_RESULT_IMAGE_RESIZE_OVER_PIXEL_LIMIT_2_VAR_0.width}x${TOOL_RESULT_IMAGE_RESIZE_OVER_PIXEL_LIMIT_2_VAR_0.height}px it is over the ${TOOL_RESULT_IMAGE_RESIZE_OVER_PIXEL_LIMIT_2_VAR_1}x${TOOL_RESULT_IMAGE_RESIZE_OVER_PIXEL_LIMIT_2_VAR_2}px limit, and this session cannot shrink images. ${TOOL_RESULT_IMAGE_RESIZE_OVER_PIXEL_LIMIT_2_VAR_3()??`Resize it to fit within ${TOOL_RESULT_IMAGE_RESIZE_OVER_PIXEL_LIMIT_2_VAR_1}x${TOOL_RESULT_IMAGE_RESIZE_OVER_PIXEL_LIMIT_2_VAR_2}px and try again.`}
