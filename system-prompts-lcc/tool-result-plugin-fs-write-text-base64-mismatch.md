<!--
name: 'Tool result: plugin fs.write text/base64 mismatch'
description: Plugin $.fs.write refusal when text does not match what base64 decodes to.
ccVersion: 2.1.334
variables:
  - TOOL_RESULT_PLUGIN_FS_WRITE_TEXT_BASE64_MISMATCH_VAR_0
  - TOOL_RESULT_PLUGIN_FS_WRITE_TEXT_BASE64_MISMATCH_VAR_1
-->
${TOOL_RESULT_PLUGIN_FS_WRITE_TEXT_BASE64_MISMATCH_VAR_0.plugin}: $.fs.write: ${TOOL_RESULT_PLUGIN_FS_WRITE_TEXT_BASE64_MISMATCH_VAR_1} refused: text is no longer what base64 reads as; a hook passes text alone, or both
